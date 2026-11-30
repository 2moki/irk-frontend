<script setup lang="ts">
import { ref } from 'vue';
import { useRouter } from 'vue-router';
import api from '@/plugins/axios';
import ApplicationHeader from '@/components/application/ApplicationHeader.vue';
import Button from 'primevue/button';
import { computed } from 'vue';
import { useI18n } from 'vue-i18n';

const router = useRouter();
const { t } = useI18n();

const fileInput = ref<HTMLInputElement | null>(null);

type DocumentTypeValue =
    | 'matura'
    | 'matura_annex'
    | 'identity_card'
    | 'olympiad_certificate'
    | 'passport'
    | 'certificate'
    | 'diploma'
    | 'disability_certificate'
    | 'other';

interface DocumentTypeOption {
    value: DocumentTypeValue;
    label: string;
}

interface UploadedFile {
    file: File;
    type: DocumentTypeValue | '';
}

const DOCUMENT_TYPES = computed<DocumentTypeOption[]>(() => [
    { value: 'matura', label: t('documents.types.matura') },
    { value: 'matura_annex', label: t('documents.types.matura_annex') },
    { value: 'identity_card', label: t('documents.types.identity_card') },
    { value: 'olympiad_certificate', label: t('documents.types.olympiad_certificate') },
    { value: 'passport', label: t('documents.types.passport') },
    { value: 'certificate', label: t('documents.types.certificate') },
    { value: 'diploma', label: t('documents.types.diploma') },
    { value: 'disability_certificate', label: t('documents.types.disability_certificate') },
    { value: 'other', label: t('documents.types.other') },
]);

const uploadedFiles = ref<UploadedFile[]>([]);
const isUploading = ref(false);
const errorMessage = ref<string | null>(null);

const ALLOWED_TYPES = ['image/jpeg', 'image/png'];
const MAX_FILE_SIZE = 5 * 1024 * 1024;

const triggerFileSelect = () => {
    fileInput.value?.click();
};

const handleFileChange = (event: Event) => {
    const target = event.target as HTMLInputElement;
    const files = target.files;

    if (!files) return;

    errorMessage.value = null;

    const newFiles: UploadedFile[] = [];

    for (let i = 0; i < files.length; i++) {
        const file = files[i];

        if (!ALLOWED_TYPES.includes(file.type)) {
            errorMessage.value = t('documents.invalidFormat', { name: file.name });
            target.value = '';
            return;
        }

        if (file.size > MAX_FILE_SIZE) {
            errorMessage.value = t('documents.fileTooLarge', { name: file.name });
            target.value = '';
            return;
        }

        const alreadyAdded = uploadedFiles.value.some(
            (item) => item.file.name === file.name,
        );

        const alreadyInSelection = newFiles.some(
            (item) => item.file.name === file.name,
        );

        if (!alreadyAdded && !alreadyInSelection) {
            newFiles.push({
                file,
                type: '',
            });
        }
    }

    uploadedFiles.value.push(...newFiles);

    if (fileInput.value) {
        fileInput.value.value = '';
    }
};

const removeFile = (index: number) => {
    uploadedFiles.value.splice(index, 1);
};

const formatSize = (bytes: number): string => {
    if (bytes === 0) return '0 Bytes';

    const k = 1024;
    const sizes = ['Bytes', 'KB', 'MB'];
    const i = Math.floor(Math.log(bytes) / Math.log(k));

    return parseFloat((bytes / Math.pow(k, i)).toFixed(2)) + ' ' + sizes[i];
};

const submitDocuments = async () => {
    if (uploadedFiles.value.length === 0) {
        errorMessage.value = t('documents.uploadRequired');
        return;
    }

    const missingType = uploadedFiles.value.some((item) => !item.type);

    if (missingType) {
        errorMessage.value = t('documents.documentTypeRequired');
        return;
    }

    isUploading.value = true;
    errorMessage.value = null;

    try {
        for (const uploaded of uploadedFiles.value) {
            const formData = new FormData();

            formData.append('document', uploaded.file);
            formData.append('type', uploaded.type);

            await api.post('v1/documents', formData);
        }

        await router.push('/application/summary');
    } catch (error: any) {
        errorMessage.value =
            error.response?.data?.message || t('documents.uploadError');
    } finally {
        isUploading.value = false;
    }
};
</script>

<template>
    <div class="mx-auto w-full max-w-5xl text-slate-800 transition-colors duration-200 dark:text-slate-100">
        <ApplicationHeader
            :current-step="5"
            :steps="6"
            :title="$t('documents.title')"
            :subtitle="$t('documents.subtitle')"
        />

        <div class="mt-8 space-y-6">
            <div
                class="rounded-2xl border border-gray-200 bg-white p-6 shadow-sm dark:border-slate-700 dark:bg-slate-800"
            >
                <div class="flex items-start gap-4">
                    <div class="flex-shrink-0 rounded-xl bg-blue-50 p-3 text-blue-600">
                        <svg
                            xmlns="http://www.w3.org/2000/svg"
                            class="h-6 w-6"
                            fill="none"
                            viewBox="0 0 24 24"
                            stroke="currentColor"
                        >
                            <path
                                stroke-linecap="round"
                                stroke-linejoin="round"
                                stroke-width="2"
                                d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"
                            />
                        </svg>
                    </div>

                    <div class="w-full flex-1">
                        <h3 class="text-lg font-semibold text-slate-800 dark:text-slate-100">{{ $t('documents.sectionTitle') }}</h3>
                        <p class="mt-1 mb-6 text-sm text-gray-500">
                            {{ $t('documents.description') }}
                        </p>

                        <input
                            type="file"
                            ref="fileInput"
                            class="hidden"
                            accept="application/pdf, image/jpeg, image/png"
                            multiple
                            @change="handleFileChange"
                        />

                        <div
                            @click="triggerFileSelect"
                            class="mb-6 cursor-pointer rounded-xl border-2 border-dashed border-gray-300 bg-slate-50 p-8 text-center transition-all hover:border-blue-500 hover:bg-blue-50/30"
                        >
                            <span class="mb-3 block text-4xl">📁</span>
                            <span class="text-sm font-medium text-blue-600 hover:text-blue-700">
                                {{ $t('documents.fileRequirements') }}
                            </span>
                            <span class="mt-1 block text-xs text-gray-400"
                                >{{ $t('documents.selectFiles') }}</span
                            >
                        </div>

                       
                        <div v-if="uploadedFiles.length > 0" class="space-y-3">
                            <h4 class="mb-2 text-xs font-bold tracking-wider text-gray-400 uppercase">
                                {{ $t('documents.selectedFiles') }} ({{ uploadedFiles.length }}):
                            </h4>

                            <div
                                v-for="(item, index) in uploadedFiles"
                                :key="item.file.name"
                                class="rounded-lg border border-gray-200 bg-slate-50 p-4 dark:border-slate-600 dark:bg-slate-700"
                            >
                                <div class="flex items-center justify-between gap-3">
                                    <div class="flex min-w-0 items-center gap-3">
                                        <span class="shrink-0 text-xl">
                                            {{ item.file.type === 'application/pdf' ? '📕' : '🖼️' }}
                                        </span>

                                        <div class="min-w-0">
                                            <p class="truncate font-medium text-slate-700 dark:text-slate-100">
                                                {{ item.file.name }}
                                            </p>

                                            <p class="text-xs text-gray-400">
                                                {{ formatSize(item.file.size) }}
                                            </p>
                                        </div>
                                    </div>

                                    <button
                                        type="button"
                                        @click="removeFile(index)"
                                        class="shrink-0 rounded-md p-1 text-gray-400 transition-colors hover:bg-gray-100 hover:text-red-500 dark:hover:bg-slate-600"
                                        :title="$t('documents.removeFile')"
                                    >
                                        <svg
                                            xmlns="http://www.w3.org/2000/svg"
                                            class="h-5 w-5"
                                            fill="none"
                                            viewBox="0 0 24 24"
                                            stroke="currentColor"
                                        >
                                            <path
                                                stroke-linecap="round"
                                                stroke-linejoin="round"
                                                stroke-width="2"
                                                d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-4v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"
                                            />
                                        </svg>
                                    </button>
                                </div>

                                <div class="mt-4">
                                    <label
                                        :for="`document-type-${index}`"
                                        class="mb-2 block text-sm font-medium text-gray-700 dark:text-gray-200"
                                    >
                                        {{ $t('documents.documentTypeLabel') }}
                                    </label>

                                    <select
                                        :id="`document-type-${index}`"
                                        v-model="item.type"
                                        class="w-full rounded-lg border border-gray-300 bg-white px-3 py-2 text-sm text-gray-800 outline-none focus:border-blue-500 focus:ring-2 focus:ring-blue-200 dark:border-slate-500 dark:bg-slate-800 dark:text-gray-100"
                                    >
                                        <option value="" disabled>
                                            {{ $t('documents.documentTypePlaceholder') }}
                                        </option>

                                        <option
                                            v-for="documentType in DOCUMENT_TYPES"
                                            :key="documentType.value"
                                            :value="documentType.value"
                                        >
                                            {{ documentType.label }}
                                        </option>
                                    </select>
                                </div>
                            </div>
                        </div>

                        <div
                            v-if="errorMessage"
                            class="mt-4 rounded-lg border border-red-100 bg-red-50 p-3 text-sm text-red-600"
                        >
                            {{ errorMessage }}
                        </div>
                    </div>
                </div>
            </div>

            <div class="flex items-center justify-between">
                <Button
                    :label="$t('stepperPagination.back')"
                    icon="pi pi-arrow-left"
                    severity="secondary"
                    outlined
                    class="rounded-lg px-6 py-3 font-bold"
                    :disabled="isUploading"
                    @click="router.push('/application/photo')"
                />
                <Button
                    :label="isUploading ? 'Przesyłanie...' : $t('stepperPagination.next')"
                    icon="pi pi-arrow-right"
                    iconPos="right"
                    class="rounded-lg px-10 py-3 text-lg font-bold shadow-lg"
                    :disabled="uploadedFiles.length === 0 || isUploading || uploadedFiles.some(item => !item.type)"
                    @click="submitDocuments"
                />
            </div>
        </div>
    </div>
</template>
