<script setup>
const inputProps = defineProps({
    label: String,
    defaultOption: String,
    selectOption: Array,
    errorText: String,
    modelValue: String,
    submitted: Boolean,
})

const emit = defineEmits(["update:modelValue"])

</script>

<template>
    <div class="w-full flex flex-col gap-2">
        <label class="text-slate-700 font-semibold after:ml-1 after:text-red-500 after:content-['*']" for="">{{ inputProps.label }}</label>
        <select @input="emit('update:modelValue', $event.target.value)"
         :class="['text-black border-2  rounded-lg p-3 focus:border-blue-500', 
            inputProps.modelValue && 'bg-blue-100 text-black font-normal border-slate-200', 
            inputProps.submitted && inputProps.errorText ? 'border-red-500 bg-red-50' : 
                'border-slate-200 focus:outline-blue-600 focus:bg-blue-100']"
        >
            <option value="">{{ inputProps.defaultOption }}</option>
            <option v-for="item in selectOption" :value=item.value>{{ item.label }}</option>
        </select>
        <p class="text-sm text-red-500" :class="inputProps.submitted && inputProps.errorText ? 'visible' : 'invisible'">{{  inputProps.errorText || 'error' }}</p>
    </div>
</template>

<style scoped></style>
