
<script setup lang="ts">
import { computed, onMounted, ref } from 'vue';
import { useRouter } from 'vue-router';
import { useAuthStore } from '@/stores/auth';
import { useMajorStore } from '@/stores/major';
import { useApplicationLanguagesStore } from '@/stores/applicationLanguages';
import { useApplicationStore } from '@/stores/application';
import { axiosInstance } from '@/services/api/axiosInstance';
import { useI18n } from 'vue-i18n';

interface ApiDocument {
    id: string | number;
    type?: string;
    name?: string;
    file_name?: string;
    original_name?: string;
    thumbnail_url?: string;
    full_url?: string;
    url?: string;
}

interface SummaryDocument {
    id: string | number;
    name: string;
    type: string;
    thumbnailUrl: string;
    fullUrl: string;
}

const router = useRouter();
const { t } = useI18n();

const authStore = useAuthStore();
const majorStore = useMajorStore();
const languagesStore = useApplicationLanguagesStore();
const applicationStore = useApplicationStore();

const documents = ref<SummaryDocument[]>([]);
const photoDocument = computed(() =>
    documents.value.find((document) => document.type === 'photo') ?? null,
);

const attachmentDocuments = computed(() =>
    documents.value.filter((document) => document.type !== 'photo'),
);
const isLoadingDocuments = ref(false);
const documentsError = ref('');

const candidate = computed(() => authStore.user);

const schoolData = computed(() => applicationStore.step4Data);

const selectedMajors = computed(() => majorStore.selectedMajors);

const languageSelections = computed(() => languagesStore.selections);

const getDocumentArray = (response: any): ApiDocument[] => {
    let data = response?.data;

    // Obsługa odpowiedzi będącej tekstem z nagłówkami HTTP
    if (typeof data === 'string') {
        const jsonStart = data.indexOf('{"data":');

        if (jsonStart !== -1) {
            data = JSON.parse(data.substring(jsonStart));
        } else {
            data = JSON.parse(data);
        }
    }

    // Standardowa odpowiedź Laravel: { data: [...] }
    if (Array.isArray(data?.data)) {
        return data.data;
    }

    if (Array.isArray(data)) {
        return data;
    }

    return [];
};

const fetchDocuments = async () => {
    isLoadingDocuments.value = true;
    documentsError.value = '';

    try {
        const response = await axiosInstance.get('/api/v1/documents');

        console.log('DOCUMENTS RESPONSE:', response.data);

        const apiDocuments = getDocumentArray(response);

        documents.value = apiDocuments.map((document, index) => ({
            id: document.id,
            name: document.type === 'photo'
                ? 'Zdjęcie legitymacyjne'
                : document.original_name
                    ?? document.file_name
                    ?? document.name
                    ?? `Dokument ${index + 1}`,
            type: document.type ?? 'other',
            thumbnailUrl: document.thumbnail_url ?? '',
            fullUrl: document.full_url ?? document.url ?? '',
        }));
    } catch (error) {
        console.error('Nie udało się pobrać dokumentów:', error);
        documentsError.value = 'Nie udało się pobrać listy dokumentów.';
    } finally {
        isLoadingDocuments.value = false;
    }
};

const deletingDocumentId = ref<number | null>(null);
const deleteError = ref('');

const documentTypeLabels: Record<string, string> = {
    matura: 'Świadectwo dojrzałości (matura)',
    matura_annex: 'Aneks do matury',
    identity_card: 'Dowód osobisty',
    olympiad_certificate: 'Zaświadczenie o olimpiadzie',
    passport: 'Paszport',
    certificate: 'Zaświadczenie',
    diploma: 'Dyplom',
    disability_certificate: 'Orzeczenie o niepełnosprawności',
    other: 'Inny dokument',
    photo: 'Zdjęcie legitymacyjne',
};

const getDocumentTypeLabel = (type: string): string => {
    return documentTypeLabels[type] ?? 'Inny dokument';
};

const deleteDocument = async (documentId: number) => {
    const confirmed = window.confirm(
        'Czy na pewno chcesz usunąć ten dokument? Tej operacji nie można cofnąć.',
    );

    if (!confirmed) return;

    deletingDocumentId.value = documentId;
    deleteError.value = '';

    try {
        await axiosInstance.delete(`/api/v1/documents/${documentId}`);

        documents.value = documents.value.filter(
            (document) => document.id !== documentId,
        );
    } catch (error) {
        console.error('Nie udało się usunąć dokumentu:', error);
        deleteError.value = 'Nie udało się usunąć dokumentu. Spróbuj ponownie.';
    } finally {
        deletingDocumentId.value = null;
    }
};

const getLanguagesForRecruitment = (recruitmentId: number) => {
    const selection = languageSelections.value.find(
        (item) => item.recruitmentId === recruitmentId,
    );

    return selection?.orderedLanguages ?? [];
};

const getBillingGroupPrice = (major: any): number => {
    return Number(major.recruitment.billing_group?.price ?? 0);
};

const getRecruitmentPrice = (major: any): number => {
    return Number(major.recruitment.price ?? 0);
};

const billingType = computed(() => {
    return selectedMajors.value[0]?.recruitment.academic_year?.billing_type ?? '';
});

const groupedFees = computed(() => {
    const groups = new Map<number, number>();

    for (const selected of selectedMajors.value) {
        const group = selected.recruitment.billing_group;

        if (group && !groups.has(group.id)) {
            groups.set(group.id, getBillingGroupPrice(selected));
        }
    }

    return Array.from(groups.values());
});

const highestFee = computed(() => {
    return Math.max(
        0,
        ...selectedMajors.value.map(getRecruitmentPrice),
    );
});

const sumFees = computed(() => {
    return selectedMajors.value.reduce(
        (sum, selected) => sum + getRecruitmentPrice(selected),
        0,
    );
});

const totalPrice = computed(() => {
    switch (billingType.value) {
        case 'highest_fee_only':
            return highestFee.value;

        case 'each_group_separately':
            return groupedFees.value.reduce((sum, price) => sum + price, 0);

        case 'each_major_separately':
            return sumFees.value;

        default:
            return 0;
    }
});

const formatPrice = (price: number | string | null | undefined) => {
    const value = Number(price ?? 0);

    return new Intl.NumberFormat('pl-PL', {
        style: 'currency',
        currency: 'PLN',
    }).format(Number.isFinite(value) ? value : 0);
};

const formatMaturityType = (type: string) => {
    const types: Record<string, string> = {
        new_matura: 'Nowa matura',
        old_matura_pre_1991: 'Stara matura (przed 1991 r.)',
        old_matura_post_1991: 'Stara matura (po 1991 r.)',
        international_baccalaureate: 'International Baccalaureate',
        european_baccalaureate: 'European Baccalaureate',
        foreign: 'Matura zagraniczna',
    };

    return types[type] ?? type ?? '—';
};

const schoolName = computed(() => {
    if (schoolData.value.hasCustomSchool) {
        return schoolData.value.school_custom_name || '—';
    }

    return schoolData.value.school?.name ?? '—';
});

const goBack = () => {
    router.push('/application/documents');
};

onMounted(async () => {
    if (!authStore.user) {
        await authStore.fetchUser();
    }

    await fetchDocuments();
});

</script>


<template>
    <div class="mx-auto w-full max-w-5xl px-4 py-8 text-gray-900 dark:text-gray-100">
        <ApplicationHeader
            :current-step="6"
            :steps="6"
            :title="$t('summary.title')"
            :subtitle="$t('summary.subtitle')"
        />

        <div class="mt-8 space-y-6">
            <!-- Dane kandydata -->
            <section class="rounded-xl border border-gray-200 bg-white p-6 shadow-sm dark:border-gray-700 dark:bg-gray-800">
                <h2 class="mb-5 text-xl font-semibold text-gray-900 dark:text-white">
                    {{ $t('summary.candidate.title') }}
                </h2>

                <div v-if="candidate" class="grid gap-5 sm:grid-cols-2">
                    <div>
                        <p class="text-sm text-gray-500 dark:text-gray-400">{{ $t('summary.candidate.firstName') }}</p>
                        <p class="mt-1 font-medium text-gray-900 dark:text-gray-100">
                            {{ candidate.first_name }}
                        </p>
                    </div>

                    <div>
                        <p class="text-sm text-gray-500 dark:text-gray-400">{{ $t('summary.candidate.middleName') }}</p>
                        <p class="mt-1 font-medium text-gray-900 dark:text-gray-100">
                            {{ candidate.middle_name || '—' }}
                        </p>
                    </div>

                    <div>
                        <p class="text-sm text-gray-500 dark:text-gray-400">{{ $t('summary.candidate.lastName') }}</p>
                        <p class="mt-1 font-medium text-gray-900 dark:text-gray-100">
                            {{ candidate.last_name }}
                        </p>
                    </div>

                    <div>
                        <p class="text-sm text-gray-500 dark:text-gray-400">{{ $t('summary.candidate.email') }}</p>
                        <p class="mt-1 break-words font-medium text-gray-900 dark:text-gray-100">
                            {{ candidate.email }}
                        </p>
                    </div>
                </div>

                <p v-else class="text-gray-500 dark:text-gray-400">
                    {{ $t('summary.candidate.fetchError') }}
                </p>
            </section>

            <!-- Kierunki -->
            <section class="rounded-xl border border-gray-200 bg-white p-6 shadow-sm dark:border-gray-700 dark:bg-gray-800">
                <h2 class="mb-5 text-xl font-semibold text-gray-900 dark:text-white">
                    {{ $t('summary.majors.title') }}
                </h2>

                <div v-if="selectedMajors.length" class="space-y-4">
                    <div
                        v-for="selected in selectedMajors"
                        :key="selected.recruitment.id"
                        class="rounded-xl border border-gray-200 bg-gray-50 p-4 dark:border-gray-600 dark:bg-gray-700/50"
                    >
                        <div class="flex flex-wrap items-start justify-between gap-3">
                            <div>
                                <p class="font-semibold text-gray-900 dark:text-white">
                                    {{ selected.priority }}.
                                    {{ selected.recruitment.major?.name ?? $t('summary.majors.fallbackName') }}
                                </p>

                                <p class="mt-1 text-sm text-gray-500 dark:text-gray-400">
                                    {{ selected.recruitment.major?.study_level ?? '' }}
                                    {{ selected.recruitment.major?.study_mode ?? '' }}
                                </p>
                            </div>

                            <p class="font-semibold text-gray-900 dark:text-gray-100">
                                {{ formatPrice(selected.recruitment.price) }}
                            </p>
                        </div>

                        <div class="mt-4 border-t border-gray-200 pt-3 dark:border-gray-600">
                            <p class="mb-2 text-sm font-medium text-gray-700 dark:text-gray-300">
                                {{ $t('summary.majors.languages') }}
                            </p>

                            <div
                                v-if="getLanguagesForRecruitment(selected.recruitment.id).length"
                                class="flex flex-wrap gap-2"
                            >
                                <span
                                    v-for="language in getLanguagesForRecruitment(selected.recruitment.id)"
                                    :key="language.id"
                                    class="rounded-full border border-gray-200 bg-white px-3 py-1 text-sm text-gray-700 dark:border-gray-600 dark:bg-gray-700 dark:text-gray-200"
                                >
                                    {{ language.priority }}. {{ language.name }}
                                </span>
                            </div>

                            <p v-else class="text-sm text-gray-500 dark:text-gray-400">
                                {{ $t('summary.majors.noLanguages') }}
                            </p>
                        </div>
                    </div>

                    <div class="rounded-lg border border-gray-200 bg-gray-50 p-4 dark:border-gray-600 dark:bg-gray-700/50">
                        <div class="flex flex-wrap items-center justify-between gap-3">
                            <span class="font-semibold text-gray-800 dark:text-gray-200">
                                {{ $t('summary.majors.totalFee') }}
                            </span>

                            <span class="text-xl font-bold text-gray-900 dark:text-white">
                                {{ formatPrice(totalPrice) }}
                            </span>
                        </div>

                        <p class="mt-2 text-xs text-gray-500 dark:text-gray-400">
                            {{ $t('summary.majors.feeDescription') }}
                        </p>
                    </div>
                </div>

                <p v-else class="text-gray-500 dark:text-gray-400">
                    {{ $t('summary.majors.noMajors') }}
                </p>
            </section>
            <!-- Wykształcenie -->
            <section class="rounded-xl border border-gray-200 bg-white p-6 shadow-sm dark:border-gray-700 dark:bg-gray-800">
                <h2 class="mb-5 text-xl font-semibold text-gray-900 dark:text-white">
                    {{ $t('summary.education.title') }}
                </h2>

                <div class="grid gap-5 sm:grid-cols-2">
                    <div>
                        <p class="text-sm text-gray-500 dark:text-gray-400">
                            {{ $t('summary.education.school') }}
                        </p>
                        <p class="mt-1 font-medium text-gray-900 dark:text-gray-100">
                            {{ schoolName }}
                        </p>
                    </div>

                    <div>
                        <p class="text-sm text-gray-500 dark:text-gray-400">
                            {{ $t('summary.education.maturityType') }}
                        </p>
                        <p class="mt-1 font-medium text-gray-900 dark:text-gray-100">
                            {{ formatMaturityType(schoolData.maturityType) }}
                        </p>
                    </div>

                    <div>
                        <p class="text-sm text-gray-500 dark:text-gray-400">
                            {{ $t('summary.education.country') }}
                        </p>
                        <p class="mt-1 font-medium text-gray-900 dark:text-gray-100">
                            {{ schoolData.country || '—' }}
                        </p>
                    </div>

                    <div>
                        <p class="text-sm text-gray-500 dark:text-gray-400">
                            {{ $t('summary.education.documentNumber') }}
                        </p>
                        <p class="mt-1 font-medium text-gray-900 dark:text-gray-100">
                            {{ schoolData.docNumber || '—' }}
                        </p>
                    </div>

                    <div>
                        <p class="text-sm text-gray-500 dark:text-gray-400">
                            {{ $t('summary.education.issueYear') }}
                        </p>
                        <p class="mt-1 font-medium text-gray-900 dark:text-gray-100">
                            {{ schoolData.docYear || '—' }}
                        </p>
                    </div>

                    <div>
                        <p class="text-sm text-gray-500 dark:text-gray-400">
                            {{ $t('summary.education.issuer') }}
                        </p>
                        <p class="mt-1 font-medium text-gray-900 dark:text-gray-100">
                            {{ schoolData.docIssuer || '—' }}
                        </p>
                    </div>
                </div>
            </section>

            <!-- Zdjęcie legitymacyjne -->
            <section class="rounded-xl border border-gray-200 bg-white p-6 shadow-sm dark:border-gray-700 dark:bg-gray-800">
                <h2 class="mb-5 text-xl font-semibold text-gray-900 dark:text-white">
                    {{ $t('summary.photo.title') }}
                </h2>

                <p v-if="isLoadingDocuments" class="text-gray-500 dark:text-gray-400">
                    {{ $t('summary.photo.loading') }}
                </p>

                <div v-else-if="photoDocument" class="flex flex-wrap items-center gap-5">
                    <a
                        v-if="photoDocument.fullUrl"
                        :href="photoDocument.fullUrl"
                        target="_blank"
                        rel="noopener noreferrer"
                        class="block"
                    >
                        <img
                            v-if="photoDocument.thumbnailUrl"
                            :src="photoDocument.thumbnailUrl"
                            :alt="$t('summary.photo.alt')"
                            class="h-40 w-32 rounded-lg border border-gray-200 bg-gray-50 object-cover shadow-sm dark:border-gray-600"
                        />

                        <div
                            v-else
                            class="flex h-40 w-32 items-center justify-center rounded-lg bg-gray-100 text-sm text-gray-500 dark:bg-gray-700 dark:text-gray-300"
                        >
                            {{ $t('summary.photo.noPreview') }}
                        </div>
                    </a>

                    <div v-else class="flex h-40 w-32 items-center justify-center rounded-lg bg-gray-100 text-sm text-gray-500 dark:bg-gray-700 dark:text-gray-300">
                        {{ $t('summary.photo.noPreview') }}
                    </div>

                    <div class="flex flex-col gap-3">
                        <p class="font-medium text-gray-900 dark:text-gray-100">
                            {{ $t('summary.photo.uploaded') }}
                        </p>

                        <a
                            v-if="photoDocument.fullUrl"
                            :href="photoDocument.fullUrl"
                            target="_blank"
                            rel="noopener noreferrer"
                            class="text-sm font-medium text-blue-600 hover:underline dark:text-blue-400"
                        >
                            {{ $t('summary.photo.open') }}
                        </a>
                    </div>
                </div>

                <p v-else class="text-gray-500 dark:text-gray-400">
                    {{ $t('summary.photo.notUploaded') }}
                </p>
            </section>

            <!-- Dokumenty -->
            <section class="rounded-xl border border-gray-200 bg-white p-6 shadow-sm dark:border-gray-700 dark:bg-gray-800">
                <h2 class="mb-5 text-xl font-semibold text-gray-900 dark:text-white">
                    {{ $t('summary.documents.title') }}
                </h2>

                <p v-if="isLoadingDocuments" class="text-gray-500 dark:text-gray-400">
                    {{ $t('summary.documents.loading') }}
                </p>

                <p v-else-if="documentsError" class="text-sm text-red-600 dark:text-red-400">
                    {{ documentsError }}
                </p>

                <p v-else-if="!attachmentDocuments.length" class="text-gray-500 dark:text-gray-400">
                    {{ $t('summary.documents.notUploaded') }}
                </p>

                <div v-else class="grid gap-4 sm:grid-cols-2">
                    <div
                        v-for="document in attachmentDocuments"
                        :key="document.id"
                        class="flex items-center gap-4 rounded-xl border border-gray-200 bg-gray-50 p-3 transition-colors dark:border-gray-600 dark:bg-gray-700/50"
                    >
                        <a
                            v-if="document.fullUrl"
                            :href="document.fullUrl"
                            target="_blank"
                            rel="noopener noreferrer"
                            class="shrink-0"
                        >
                            <img
                                v-if="document.thumbnailUrl"
                                :src="document.thumbnailUrl"
                                :alt="document.name"
                                class="h-20 w-20 rounded-lg border border-gray-200 object-cover dark:border-gray-600"
                            />

                            <div
                                v-else
                                class="flex h-20 w-20 items-center justify-center rounded-lg bg-gray-200 text-sm font-semibold text-gray-700 dark:bg-gray-600 dark:text-gray-100"
                            >
                                {{ document.name.toLowerCase().endsWith('.pdf') ? $t('summary.documents.pdf') : $t('summary.documents.file') }}
                            </div>
                        </a>

                        <div
                            v-else
                            class="flex h-20 w-20 shrink-0 items-center justify-center rounded-lg bg-gray-200 text-gray-700 dark:bg-gray-600 dark:text-gray-100"
                        >
                            {{ $t('summary.documents.file') }}
                        </div>

                        <div class="min-w-0 flex-1">
                            <p class="break-words font-medium text-gray-900 dark:text-gray-100">
                                {{ document.name }}
                            </p>

                            <p class="mt-1 text-sm text-gray-500 dark:text-gray-400">
                                {{ getDocumentTypeLabel(document.type) }}
                            </p>

                            <a
                                v-if="document.fullUrl"
                                :href="document.fullUrl"
                                target="_blank"
                                rel="noopener noreferrer"
                                class="mt-2 inline-block text-sm font-medium text-blue-600 hover:underline dark:text-blue-400"
                            >
                                {{ $t('summary.documents.open') }}
                            </a>
                        </div>
                    </div>
                </div>

                <p v-if="deleteError" class="mt-4 text-sm text-red-600 dark:text-red-400">
                    {{ deleteError }}
                </p>
            </section>
        </div>

        <!-- Nawigacja -->
        <div class="mt-8 flex justify-between gap-4">
            <button
                type="button"
                class="rounded-lg border border-gray-300 bg-white px-6 py-3 font-medium text-gray-700 transition hover:bg-gray-50 dark:border-gray-600 dark:bg-gray-800 dark:text-gray-200 dark:hover:bg-gray-700"
                @click="goBack"
            >
                {{ $t('summary.navigation.back') }}
            </button>
        </div>
    </div>
</template>