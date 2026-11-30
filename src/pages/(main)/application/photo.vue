
<script setup lang="ts">
import { onBeforeUnmount, ref } from 'vue';
import { useRouter } from 'vue-router';
import { axiosInstance } from '@/services/api/axiosInstance';
import ApplicationHeader from '@/components/application/ApplicationHeader.vue';
import Button from 'primevue/button';
import { useI18n } from 'vue-i18n';

const router = useRouter();
const { t } = useI18n();

const fileInput = ref<HTMLInputElement | null>(null);
const selectedFile = ref<File | null>(null);
const previewUrl = ref<string | null>(null);
const isUploading = ref(false);
const errorMessage = ref<string | null>(null);

const ALLOWED_TYPES = ['image/jpeg', 'image/png'];
const MAX_FILE_SIZE = 2 * 1024 * 1024;

const clearPreviewUrl = () => {
    if (previewUrl.value?.startsWith('blob:')) {
        URL.revokeObjectURL(previewUrl.value);
    }
};

onBeforeUnmount(() => {
    clearPreviewUrl();
});

const triggerFileSelect = () => {
    fileInput.value?.click();
};

const handleFileChange = (event: Event) => {
    const target = event.target as HTMLInputElement;
    const file = target.files?.[0];

    if (!file) return;

    if (!ALLOWED_TYPES.includes(file.type)) {
        errorMessage.value = t('photo.errors.invalidFormat');
        target.value = '';
        return;
    }

    if (file.size > MAX_FILE_SIZE) {
        errorMessage.value = t('photo.errors.fileTooLarge');
        target.value = '';
        return;
    }

    clearPreviewUrl();

    errorMessage.value = null;
    selectedFile.value = file;
    previewUrl.value = URL.createObjectURL(file);
};

const removePhoto = () => {
    clearPreviewUrl();

    selectedFile.value = null;
    previewUrl.value = null;
    errorMessage.value = null;

    if (fileInput.value) {
        fileInput.value.value = '';
    }
};

const submitPhoto = async () => {
    if (!selectedFile.value) {
        errorMessage.value = t('photo.errors.fileRequired');
        return;
    }

    isUploading.value = true;
    errorMessage.value = null;

    const formData = new FormData();
    formData.append('document', selectedFile.value);
    formData.append('type', 'photo');

    try {
        await axiosInstance.post('/api/v1/documents', formData, {
            headers: {
                'Content-Type': 'multipart/form-data',
            },
        });

        await router.push('/application/documents');
    } catch (error: unknown) {
        const responseMessage = (
            error as {
                response?: {
                    data?: {
                        message?: string;
                    };
                };
            }
        ).response?.data?.message;

        errorMessage.value = responseMessage || t('photo.errors.uploadError');
    } finally {
        isUploading.value = false;
    }
};
</script>

<template>
    <div class="mx-auto w-full max-w-5xl text-slate-800 transition-colors duration-200 dark:text-slate-100">
        <ApplicationHeader
            :current-step="4"
            :steps="6"
            :title="$t('photo.title')"
            :subtitle="$t('photo.subtitle')"
        />
        <div class="mt-8 space-y-6">
            <div class="rounded-2xl border border-gray-200 bg-white p-6 shadow-sm dark:border-slate-700 dark:bg-slate-800">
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
                                d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z"
                            />
                            <path
                                stroke-linecap="round"
                                stroke-linejoin="round"
                                stroke-width="2"
                                d="M15 13a3 3 0 11-6 0 3 3 0 016 0z"
                            />
                        </svg>
                    </div>

                    <div class="w-full flex-1">
                        <h3 class="text-lg font-semibold text-slate-800 dark:text-slate-100">
                            {{ $t('photo.sectionTitle') }}
                        </h3>

                        <p class="mt-1 mb-6 text-sm text-gray-500 dark:text-slate-400">
                            {{ $t('photo.description') }}
                        </p>

                        <input
                            ref="fileInput"
                            type="file"
                            class="hidden"
                            accept="image/jpeg,image/png"
                            @change="handleFileChange"
                        />

                        <div class="mx-auto max-w-md">
                            <div
                                v-if="!previewUrl"
                                class="cursor-pointer rounded-xl border-2 border-dashed border-gray-300 bg-slate-50 p-8 text-center transition-all hover:border-blue-500 hover:bg-blue-50/30 dark:border-slate-600 dark:bg-slate-700"
                                @click="triggerFileSelect"
                            >
                                <span class="mb-3 block text-4xl">📷</span>
                                <span class="text-sm font-medium text-blue-600 hover:text-blue-700">
                                    {{ $t('photo.selectFile') }}
                                </span>
                                <span class="mt-1 block text-xs text-gray-400">
                                    {{ $t('photo.fileRequirements') }}
                                </span>
                            </div>

                            <div
                                v-else
                                class="flex flex-col items-center rounded-xl border border-gray-200 bg-slate-50 p-4 dark:border-slate-600 dark:bg-slate-700"
                            >
                                <div class="h-52 w-40 overflow-hidden rounded-lg border border-gray-300 bg-white shadow-md">
                                    <img
                                        :src="previewUrl"
                                        :alt="$t('photo.previewAlt')"
                                        class="h-full w-full object-cover"
                                    />
                                </div>

                                <button
                                    type="button"
                                    class="mt-4 flex items-center gap-1 text-xs font-semibold text-red-500 hover:text-red-700"
                                    @click="removePhoto"
                                >
                                    ❌ {{ $t('photo.removePhoto') }}
                                </button>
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
                    @click="router.push('/application/education')"
                />

                <Button
                    :label="isUploading ? 'Przesyłanie...' : $t('stepperPagination.next')"
                    icon="pi pi-arrow-right"
                    iconPos="right"
                    class="rounded-lg px-10 py-3 text-lg font-bold shadow-lg"
                    :disabled="!selectedFile || isUploading"
                    @click="submitPhoto"
                />
            </div>
        </div>
    </div>
</template>
