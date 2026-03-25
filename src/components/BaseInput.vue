<script setup>
const inputProps = defineProps({
    label: String,
    placeholder: String,
    errorText: String,
    type: String,
    modelValue: String,
    submitted: Boolean,
})

const emit = defineEmits(["update:modelValue"])
</script>

<template>
    <div class="w-full flex flex-col gap-2">
        <label class="text-slate-700 font-semibold after:ml-1 after:text-red-500 after:content-['*']" for="">{{ inputProps.label }}</label>
        <input @input="emit('update:modelValue', $event.target.value)" 
        :class="['font-medium text-slate-400 border-2  rounded-lg p-3', 
            inputProps.modelValue && 'bg-blue-100 text-black font-normal border-slate-200', 
            inputProps.submitted && inputProps.errorText ? 'border-red-500 bg-red-50 text-red-600 focus:outline-blue-600 focus:bg-blue-100 focus:text-black' : 
                'border-slate-200 focus:outline-blue-600 focus:bg-blue-100 focus:text-black not-placeholder-shown:text-black not-placeholder-shown:font-normal']"

        :type=inputProps.type :placeholder=inputProps.placeholder required :value="inputProps.modelValue ">
        <p class="text-sm text-red-500" :class="inputProps.submitted && inputProps.errorText ? 'visible' : 'invisible'">{{  inputProps.errorText || 'error' }}</p>
    </div>
</template>

<style scoped></style>
