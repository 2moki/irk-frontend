<script setup lang="ts">
import { computed, onMounted, reactive, ref } from 'vue';
import { useToast } from 'primevue/usetoast';
import { useI18n } from 'vue-i18n';
const { t } = useI18n();

import AutoComplete from 'primevue/autocomplete';
import InputText from 'primevue/inputtext';
import Dropdown from 'primevue/dropdown';
import Checkbox from 'primevue/checkbox';
import Button from 'primevue/button';

import ApplicationHeader from '@/components/application/ApplicationHeader.vue';

import { useApplicationStore } from '@/stores/application';
import { useCountryStore } from '@/stores/country';
import { useRouter } from 'vue-router';

const toast = useToast();
const appStore = useApplicationStore();
const countriesStore = useCountryStore();
const router = useRouter();

interface MaturaSubject {
    subject: string;
    grade: string;
}

const maturityOptions = computed(() => [
    { label: t('education.maturityOptions.placeholder'), value: '' },
    { label: t('education.maturityOptions.newMatura'), value: 'new_matura' },
    { label: t('education.maturityOptions.oldMaturaPre1991'), value: 'old_matura_pre_1991' },
    { label: t('education.maturityOptions.oldMaturaPost1991'), value: 'old_matura_post_1991' },
    { label: t('education.maturityOptions.internationalBaccalaureate'), value: 'international_baccalaureate' },
    { label: t('education.maturityOptions.europeanBaccalaureate'), value: 'european_baccalaureate' },
    { label: t('education.maturityOptions.foreign'), value: 'foreign' },
]);

const formData = reactive({
    school: null as any,
    hasCustomSchool: false,
    school_custom_name: '',
    maturityType: '',
    country: 'Polska' as any,
    docNumber: '',
    docYear: '',
    docIssuer: '',
    maturaSubjects: [] as MaturaSubject[],
});

const errors = reactive({
    school_id: '',
    school_custom_name: '',
    maturityType: '',
    country_id: '',
    docNumber: '',
    docYear: '',
    docIssuer: '',
    maturaSubjects: '',
});

const filteredCountries = ref<any[]>([]);

const isOldMatura = computed(() => {
    return [
        'old_matura_pre_1991',
        'old_matura_post_1991',
    ].includes(formData.maturityType);
});

const isForeignMatura = computed(() => {
    return [
        'international_baccalaureate',
        'european_baccalaureate',
        'foreign',
    ].includes(formData.maturityType);
});

const addMaturaSubject = () => {
    formData.maturaSubjects.push({
        subject: '',
        grade: '',
    });

    errors.maturaSubjects = '';
};

const removeMaturaSubject = (index: number) => {
    formData.maturaSubjects.splice(index, 1);
    errors.maturaSubjects = '';
};

const handleYearInput = () => {
    formData.docYear = formData.docYear.replace(/\D/g, '');
    errors.docYear = '';
};

const handleMaturityChange = () => {
    errors.maturityType = '';

    if (!isForeignMatura.value) {
        formData.country = 'Polska';
        errors.country_id = '';
    } else {
        formData.country = null;
    }

    if (!isOldMatura.value) {
        formData.maturaSubjects = [];
        errors.maturaSubjects = '';
    }
};

const handleSchoolModeChange = () => {
    errors.school_id = '';
    errors.school_custom_name = '';

    if (formData.hasCustomSchool) {
        formData.school = null;
    } else {
        formData.school_custom_name = '';
    }
};

onMounted(async () => {
    try {
        if (typeof countriesStore.fetchCountries === 'function') {
            await countriesStore.fetchCountries();
        }
    } catch (e) {
        console.error('Błąd pobierania krajów:', e);
    }

   if (appStore.step4Data) {
    Object.assign(formData, appStore.step4Data);

    if (!Array.isArray(formData.maturaSubjects)) {
            formData.maturaSubjects = [];
        }

        // Przywrócenie poprawnego obiektu szkoły dla PrimeVue AutoComplete
        if (formData.school && typeof formData.school === 'object') {
            formData.school = {
                ...formData.school,
                label: formData.school.name
                    ? `${formData.school.name}${
                        formData.school.city
                            ? ` — ${formData.school.city}`
                            : ''
                    }`
                    : '',
            };
        }
    }
});

interface School {
    id: number | string;
    name: string;
    city?: string;
    label: string;
}

const filteredSchools = ref<School[]>([]);
const isSearchingSchools = ref(false);

let schoolSearchTimeout: ReturnType<typeof setTimeout> | null = null;

const API_URL = 'https://api.mapaoswiatowa.pl/api';

const searchSchool = (event: { query: string }) => {
    const query = event.query?.trim() ?? '';

    if (schoolSearchTimeout) {
        clearTimeout(schoolSearchTimeout);
    }

    if (query.length < 2) {
        filteredSchools.value = [];
        return;
    }

    schoolSearchTimeout = setTimeout(async () => {
        isSearchingSchools.value = true;

        try {
            const params = new URLSearchParams({
                city: query,
                type: 'SECONDARY_SCHOOL',
                limit: '100',
                page: '1',
            });

            const response = await fetch(
                `${API_URL}/institutions?${params.toString()}`
            );

            if (!response.ok) {
                throw new Error(`Błąd API szkół: ${response.status}`);
            }

            const data = await response.json();

            const institutions = Array.isArray(data?.institutions)
                ? data.institutions
                : [];

            filteredSchools.value = institutions
                .filter((school: any) => school.id && school.name)
                .map((school: any) => ({
                    id: school.id,
                    name: school.name,
                    label: school.name,
                }));

        } catch (error) {
            console.error('Błąd wyszukiwania szkół:', error);

            filteredSchools.value = [];

            toast.add({
                severity: 'error',
                summary: t('education.notifications.searchErrorTitle'),
                detail: t('education.notifications.schoolsFetchError'),
                life: 3000,
            });
        } finally {
            isSearchingSchools.value = false;
        }
    }, 350);
};

const searchCountry = (event: { query: string }) => {
    const query = event.query ? event.query.toLowerCase().trim() : '';
    const rawCountries = countriesStore.countries || [];

    if (!query) {
        filteredCountries.value = [...rawCountries];
    } else {
        filteredCountries.value = rawCountries.filter(
            (country: any) =>
                country.name_pl &&
                country.name_pl.toLowerCase().includes(query),
        );
    }
};

const validateForm = () => {
    let isValid = true;

    Object.keys(errors).forEach((key) => {
        errors[key as keyof typeof errors] = '';
    });

    if (!formData.hasCustomSchool) {
        if (!formData.school || !formData.school.id) {
            errors.school_id = 'Wskazanie szkoły z listy jest wymagane.';
            isValid = false;
        }
    } else {
        if (
            !formData.school_custom_name ||
            formData.school_custom_name.trim().length < 3
        ) {
            errors.school_custom_name =
                'Wpisz pełną nazwę szkoły (min. 3 znaki).';
            isValid = false;
        }
    }

    if (!formData.maturityType) {
        errors.maturityType = 'Wybór rodzaju matury jest wymagany.';
        isValid = false;
    }

    if (isForeignMatura.value && (!formData.country || !formData.country.id)) {
        errors.country_id = 'Wybór państwa jest wymagany.';
        isValid = false;
    }

    if (!formData.docNumber || formData.docNumber.trim().length < 3) {
        errors.docNumber = 'Wpisz poprawny numer dokumentu.';
        isValid = false;
    }

    const yearRegex = /^\d{4}$/;

    if (!formData.docYear) {
        errors.docYear = 'Pole wymagane.';
        isValid = false;
    } else if (!yearRegex.test(formData.docYear)) {
        errors.docYear = 'Wpisz poprawny rok (4 cyfry).';
        isValid = false;
    }

    if (!formData.docIssuer || formData.docIssuer.trim().length < 3) {
        errors.docIssuer = 'Podaj instytucję wystawiającą.';
        isValid = false;
    }

    // Walidacja przedmiotów i ocen dla starej matury
    if (isOldMatura.value) {
        if (formData.maturaSubjects.length === 0) {
            errors.maturaSubjects =
                'Dodaj przynajmniej jeden przedmiot i jego ocenę.';
            isValid = false;
        } else {
            const hasIncompleteSubject = formData.maturaSubjects.some(
                (item) =>
                    !item.subject.trim() ||
                    !item.grade.trim(),
            );

            if (hasIncompleteSubject) {
                errors.maturaSubjects =
                    'Uzupełnij nazwę i ocenę każdego przedmiotu.';
                isValid = false;
            }
        }
    }

    return isValid;
};

const handleSubmit = async () => {
    if (!validateForm()) {
        toast.add({
            severity: 'warn',
            summary: t('education.notifications.formErrorsTitle'),
            detail: t('education.notifications.correctHighlightedFields'),
            life: 3000,
        });

        return;
    }

    try {
        const payload = {
            school: formData.school,
            hasCustomSchool: formData.hasCustomSchool,
            school_custom_name: formData.school_custom_name,
            maturityType: formData.maturityType,
            country: formData.country,
            docNumber: formData.docNumber,
            docYear: formData.docYear,
            docIssuer: formData.docIssuer,
            maturaSubjects: isOldMatura.value
                ? formData.maturaSubjects
                : [],
        };

        if (typeof appStore.updateStep4 === 'function') {
            appStore.updateStep4(payload);
        }

        toast.add({
            severity: 'success',
            summary: t('education.notifications.successTitle'),
            detail: t('education.notifications.proceeding'),
            life: 3000,
        });

        await router.push('/application/photo');
    } catch (error) {
        console.error(error);
    }
};

const handleBack = () => {
    router.push('/application/language-selection');
};
</script>

<template>
    <div class="mx-auto w-full max-w-5xl text-slate-800 transition-colors duration-200 dark:text-slate-100">
        <ApplicationHeader
            :current-step="3"
            :steps="6"
            :title="$t('education.title')"
            :subtitle="$t('education.subtitle')"
        />

        <form @submit.prevent="handleSubmit" class="mt-8 space-y-6">
            <div
                class="flex flex-col gap-4 rounded-2xl border border-gray-200 bg-white p-6 shadow-sm dark:border-slate-700 dark:bg-slate-800"
            >
                <div class="mb-2 flex items-center gap-3">
                    <div class="rounded-xl bg-blue-100 p-2.5 text-blue-700 dark:bg-blue-900/50 dark:text-blue-400">
                        <i class="pi pi-graduation-cap text-xl"></i>
                    </div>
                    <h2 class="text-lg font-bold text-[#1e293b] dark:text-white">
                        {{ $t('education.schoolSectionTitle') }}
                    </h2>
                </div>

                <div class="flex flex-col gap-2">
                    <label class="text-sm font-semibold text-gray-700 dark:text-gray-300">
                        {{ $t('education.searchSchool') }}
                    </label>

                    <div v-if="!formData.hasCustomSchool" class="w-full">
                        <AutoComplete
                            v-model="formData.school"
                            :suggestions="filteredSchools"
                            optionLabel="label"
                            dataKey="id"
                            :placeholder="$t('education.schoolPlaceholder')"
                            @complete="searchSchool"
                            @change="errors.school_id = ''"
                            :loading="isSearchingSchools"
                            dropdown
                            appendTo="self"
                            class="w-full"
                            :inputClass="{ 'p-invalid': errors.school_id }"
                        />
                        <small v-if="errors.school_id" class="p-error mt-1 block text-red-500 dark:text-red-400">{{
                            errors.school_id
                        }}</small>
                    </div>

                    <div v-else class="w-full">
                        <InputText
                            v-model="formData.school_custom_name"
                            @input="errors.school_custom_name = ''"
                            :placeholder="$t('education.customSchoolPlaceholder')"
                            class="w-full"
                            :class="{ 'p-invalid': errors.school_custom_name }"
                        />
                        <small
                            v-if="errors.school_custom_name"
                            class="p-error mt-1 block text-red-500 dark:text-red-400"
                            >{{ errors.school_custom_name }}</small
                        >
                    </div>

                    <div class="mt-2 flex items-center gap-2">
                        <Checkbox
                            id="hasCustomSchool"
                            v-model="formData.hasCustomSchool"
                            :binary="true"
                            @change="handleSchoolModeChange"
                        />
                        <label
                            for="hasCustomSchool"
                            class="cursor-pointer text-xs font-medium text-gray-600 select-none dark:text-gray-400"
                        >
                            {{ $t('education.schoolNotListed') }}
                        </label>
                    </div>
                </div>
            </div>

            <div
                class="flex flex-col gap-4 rounded-2xl border border-gray-200 bg-white p-6 shadow-sm dark:border-slate-700 dark:bg-slate-800"
            >
                <div class="mb-2 flex items-center gap-3">
                    <div class="rounded-xl bg-blue-100 p-2.5 text-blue-700 dark:bg-blue-900/50 dark:text-blue-400">
                        <i class="pi pi-file text-xl"></i>
                    </div>
                    <h2 class="text-lg font-bold text-[#1e293b] dark:text-white">{{ $t('education.documentTypeSectionTitle') }}</h2>
                </div>

                <div class="grid grid-cols-1 gap-6 md:grid-cols-2">
                    <div class="flex flex-col gap-2">
                        <label class="text-sm font-semibold text-gray-700 dark:text-gray-300"
                            >{{ $t('education.maturityTypeLabel') }}</label
                        >
                        <Dropdown
                            v-model="formData.maturityType"
                            :options="maturityOptions"
                            optionLabel="label"
                            optionValue="value"
                            :placeholder="$t('education.maturityPlaceholder')"
                            @change="handleMaturityChange"
                            class="w-full"
                            :class="{ 'p-invalid': errors.maturityType }"
                        />
                        <small v-if="errors.maturityType" class="p-error mt-1 block text-red-500 dark:text-red-400">{{
                            errors.maturityType
                        }}</small>
                    </div>

                    <div class="flex flex-col gap-2">
                        <label class="text-sm font-semibold text-gray-700 dark:text-gray-300"
                            >{{ $t('education.countryLabel') }}</label
                        >
                        <div class="w-full">
                            <AutoComplete
                                v-if="isForeignMatura"
                                v-model="formData.country"
                                :suggestions="filteredCountries"
                                optionLabel="name_pl"
                                dataKey="id"
                                :placeholder="$t('education.countryPlaceholder')"
                                @complete="searchCountry"
                                @change="errors.country_id = ''"
                                dropdown
                                class="w-full"
                                :inputClass="{ 'p-invalid': errors.country_id }"
                            />
                            <InputText
                                v-else
                                :value="$t('education.poland')"
                                disabled
                                class="w-full cursor-not-allowed bg-gray-100 text-gray-500 opacity-70 dark:bg-slate-700 dark:text-gray-400"
                            />
                        </div>
                        <small
                            v-if="errors.country_id && isForeignMatura"
                            class="p-error mt-1 block text-red-500 dark:text-red-400"
                            >{{ errors.country_id }}</small
                        >
                    </div>
                </div>
            </div>

            <div
                class="flex flex-col gap-4 rounded-2xl border border-gray-200 bg-white p-6 shadow-sm dark:border-slate-700 dark:bg-slate-800"
            >
                <div class="mb-2 flex items-center gap-3">
                    <div class="rounded-xl bg-blue-100 p-2.5 text-blue-700 dark:bg-blue-900/50 dark:text-blue-400">
                        <i class="pi pi-id-card text-xl"></i>
                    </div>
                    <h2 class="text-lg font-bold text-[#1e293b] dark:text-white">{{ $t('education.certificateDetailsTitle') }}</h2>
                </div>

                <div class="grid grid-cols-1 gap-6 md:grid-cols-3">
                    <div class="flex flex-col gap-2">
                        <label class="text-sm font-semibold text-gray-700 dark:text-gray-300">{{ $t('education.documentNumber') }}</label>
                        <InputText
                            v-model="formData.docNumber"
                            @input="errors.docNumber = ''"
                            :placeholder="$t('education.documentNumberPlaceholder')"
                            class="w-full"
                            :class="{ 'p-invalid': errors.docNumber }"
                        />
                        <small v-if="errors.docNumber" class="p-error mt-1 block text-red-500 dark:text-red-400">{{
                            errors.docNumber
                        }}</small>
                    </div>

                    <div class="flex flex-col gap-2">
                        <label class="text-sm font-semibold text-gray-700 dark:text-gray-300">{{ $t('education.issueYear') }}</label>
                        <InputText
                            v-model="formData.docYear"
                            @input="handleYearInput"
                            :placeholder="$t('education.issueYearPlaceholder')"
                            class="w-full"
                            maxlength="4"
                            :class="{ 'p-invalid': errors.docYear }"
                        />
                        <small v-if="errors.docYear" class="p-error mt-1 block text-red-500 dark:text-red-400">{{
                            errors.docYear
                        }}</small>
                    </div>

                    <div class="flex flex-col gap-2">
                        <label class="text-sm font-semibold text-gray-700 dark:text-gray-300">{{ $t('education.issuingAuthority') }}</label>
                        <InputText
                            v-model="formData.docIssuer"
                            @input="errors.docIssuer = ''"
                            :placeholder="$t('education.issuingAuthorityPlaceholder')"
                            class="w-full"
                            :class="{ 'p-invalid': errors.docIssuer }"
                        />
                        <small v-if="errors.docIssuer" class="p-error mt-1 block text-red-500 dark:text-red-400">{{
                            errors.docIssuer
                        }}</small>
                    </div>
                </div>

                <div
                    class="flex items-start gap-3 rounded-xl border border-gray-200/60 bg-gray-50 p-4 dark:border-slate-700/50 dark:bg-slate-900/40"
                >
                    <i class="pi pi-info-circle mt-0.5 text-slate-600 dark:text-slate-400"></i>
                    <p class="text-xs leading-relaxed text-gray-600 dark:text-gray-400">
                        {{ $t('education.documentInfo') }}
                    </p>
                </div>
            </div>
            <!-- Przedmioty i oceny - tylko dla starej matury -->
            <div
                v-if="isOldMatura"
                class="flex flex-col gap-4 rounded-2xl border border-gray-200 bg-white p-6 shadow-sm dark:border-slate-700 dark:bg-slate-800"
            >
                <div class="mb-2 flex items-center gap-3">
                    <div class="rounded-xl bg-blue-100 p-2.5 text-blue-700 dark:bg-blue-900/50 dark:text-blue-400">
                        <i class="pi pi-book text-xl"></i>
                    </div>

                    <div>
                        <h2 class="text-lg font-bold text-[#1e293b] dark:text-white">
                            {{ $t('education.oldMaturaSubjectsTitle') }}
                        </h2>
                        <p class="text-sm text-gray-500 dark:text-gray-400">
                            {{ $t('education.oldMaturaSubjectsDescription') }}
                        </p>
                    </div>
                </div>

                <div
                    v-for="(item, index) in formData.maturaSubjects"
                    :key="index"
                    class="grid grid-cols-1 items-end gap-4 rounded-xl border border-gray-200 p-4 dark:border-slate-700 md:grid-cols-[1fr_1fr_auto]"
                >
                    <div class="flex flex-col gap-2">
                        <label class="text-sm font-semibold text-gray-700 dark:text-gray-300">
                            {{ $t('education.subject') }}
                        </label>

                        <InputText
                            v-model="item.subject"
                            :placeholder="$t('education.subjectPlaceholder')"
                            class="w-full"
                        />
                    </div>

                    <div class="flex flex-col gap-2">
                        <label class="text-sm font-semibold text-gray-700 dark:text-gray-300">
                            {{ $t('education.grade') }}
                        </label>

                        <InputText
                            v-model="item.grade"
                            :placeholder="$t('education.gradePlaceholder')"
                            class="w-full"
                        />
                    </div>

                    <Button
                        type="button"
                        :aria-label="$t('education.removeSubject')"
                        icon="pi pi-trash"
                        severity="danger"
                        outlined
                        class="rounded-lg"
                        @click="removeMaturaSubject(index)"
                    />
                </div>

                <small
                    v-if="errors.maturaSubjects"
                    class="block text-red-500 dark:text-red-400"
                >
                    {{ errors.maturaSubjects }}
                </small>

                <Button
                    type="button"
                    :label="$t('education.addSubject')"
                    icon="pi pi-plus"
                    severity="secondary"
                    outlined
                    class="w-full rounded-lg"
                    @click="addMaturaSubject"
                />
            </div>

            <div class="flex items-center justify-between">
                <Button
                    type="button"
                    :label="$t('stepperPagination.back')"
                    icon="pi pi-arrow-left"
                    severity="secondary"
                    outlined
                    class="rounded-lg px-6 py-3 font-bold"
                    @click="handleBack"
                />
                <Button
                    type="submit"
                    :label="$t('stepperPagination.next')"
                    icon="pi pi-arrow-right"
                    iconPos="right"
                    class="rounded-lg px-10 py-3 text-lg font-bold shadow-lg"
                />
            </div>
        </form>
    </div>
</template>
<style scoped>
:deep(.p-autocomplete) {
    width: 100%;
}

:deep(.p-autocomplete-input) {
    width: 100%;
    min-width: 0;
}

:deep(.p-autocomplete-overlay) {
    max-width: 100%;
    box-sizing: border-box;
}

:deep(.p-autocomplete-list) {
    max-width: 100%;
}

:deep(.p-autocomplete-option) {
    white-space: normal;
    overflow-wrap: anywhere;
}
</style>