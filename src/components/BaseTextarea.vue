<script setup>
const inputProps = defineProps({
    label: String,
    palcehoder: String,
})
</script>

<template>
    <div class="w-full flex flex-col gap-2">
        <label for="bio">{{ inputProps.label }}</label>
        <textarea name="bio" id="" :placeholder=inputProps.palcehoder class="font-medium text-slate-400 border-2 border-slate-200 rounded-lg p-3 h-30 focus:outline-blue-600
        not-placeholder-shown:text-black not-placeholder-shown:font-normal focus:text-black focus:font-normal"></textarea>
    </div>
</template>

<style scoped></style>
