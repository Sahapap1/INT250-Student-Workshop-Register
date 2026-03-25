<script setup>
const inputProps = defineProps({
    modelValue: Boolean,
    label: String,
    submitted: Boolean,
    errorText: String
})

const emit = defineEmits(["update:modelValue"])
</script>

<template>
    <div class="w-full flex gap-2 mb-5">
        <input id="agree" type="checkbox" :checked="inputProps.modelValue"  @change="emit('update:modelValue', $event.target.checked)">
        <label for="agree" class="text-slate-700">{{ inputProps.label }}</label>
    </div>
    <p class="text-sm text-red-500" :class="inputProps.submitted && inputProps.errorText ? 'visible' : 'invisible'">{{  inputProps.errorText || 'error' }}</p>
</template>

<style scoped></style>
