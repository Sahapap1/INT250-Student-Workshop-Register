<script setup>
const inputProps = defineProps({
    label: String,
    radioOption: Array,
    errorText: String,
    modelValue: String,
    submitted: Boolean,
})


const emit = defineEmits(["update:modelValue"])
</script>

<template>
    <div class="w-full flex flex-col gap-2 ">
        <label class="text-slate-700 font-semibold after:ml-1 after:text-red-500 after:content-['*']" for="">{{
            inputProps.label }}</label>
        <div class="grid grid-cols-2 md:grid-cols-4 gap-2 shrink">
            <label :key="item.value" v-for="item in radioOption"
                class="border-2 border-slate-200 rounded-lg p-4 flex justify-between has-checked:border-blue-500  cursor-pointer">
                <div>
                    <p class="font-semibold text-slate-800">{{ item.label }}</p>
                    <p class="text-xs font-medium text-slate-400">{{ item.detail }}</p>
                </div>
                <div class="pl-2">
                    <input  :value=item.value :name=inputProps.label type="radio" class="size-4 accent-blue-500 " :checked="inputProps.modelValue === item.value" @change="emit('update:modelValue', item.value)">
                </div>
            </label>
        </div>
        <p class="text-sm text-red-500" :class="inputProps.submitted && inputProps.errorText ? 'visible' : 'invisible'">{{ inputProps.errorText || 'error' }}</p>
    </div>
</template>

<style scoped></style>
