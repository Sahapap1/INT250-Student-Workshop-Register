<script setup>
import { computed, reactive, ref } from "vue";
import BaseInput from "./components/BaseInput.vue";
import BaseSelect from "./components/BaseSelect.vue";
import BaseTextarea from "./components/BaseTextarea.vue";
import BaseRadioGroup from "./components/BaseRadioGroup.vue";
import BaseCheckbox from "./components/BaseCheckbox.vue";


const form = reactive({
  fullName: "",
  studentId: "",
  email: "",
  password: "",
  program: "",
  yearLevel: "",
  bio: "",
  track: "",
  agree: false,
})
const maxTextAreaLangth = 200;

const submitted = ref(false)

const programOptions = [
  { label: "Computer Science", value: "CS" },
  { label: "Digital Service Innovation", value: "DSI" },
  { label: "Information Technology", value: "IT" },
  { label: "Software Engineering", value: "SE" },
]

const trackOptions = [
  { label: "Frontend UI Development", value: "frontend" },
  { label: "Backend API Design", value: "backend" },
  { label: "UX/UI Design", value: "ux" },
  { label: "AI for Productivity", value: "ai" },
]

const yearOptions = [
  { label: "Year 1", value: "1", detail: "Beginner student level" },
  { label: "Year 2", value: "2", detail: "Interrmediate foundation" },
  { label: "Year 3", value: "3", detail: "Project-focused stage" },
  { label: "Year 4", value: "4", detail: "Intership or capstone stage" },
]

const errors = computed(() => {
  const e = {}

  if (!form.fullName.trim()) e.fullName = "Full name is required."

  if (!form.studentId.trim()) {
    e.studentId = "Student ID is required."
  } else if (!/^\d{11}$/.test(form.studentId)) {
    e.studentId = "Student ID must be 10 digits."
  }

  if (!form.email.trim()) {
    e.email = "Email is required."
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) {
    e.email = "Please enter a valid email address."
  }

  if (!form.password.trim()) {
    e.password = "Password is required."
  } else if (form.password.length < 8) {
    e.password = "Password must be at least 8 characters."
  }

  if (!form.program) e.program = "Please select your program."
  if (!form.yearLevel) e.yearLevel = "Please select your year level."
  if (!form.track) e.track = "Please choose a workshop track."
  if (!form.agree) e.agree = "You must accept the terms before submitting."

  return e
})

const isFormValid = computed(() => Object.keys(errors.value).length === 0)

function handleSubmit() {
  submitted.value = true

  if (!isFormValid.value) return

  alert("Registration submitted successfully!")

  form.fullName = ""
  form.studentId = ""
  form.email = ""
  form.password = ""
  form.program = ""
  form.yearLevel = ""
  form.bio = ""
  form.track = ""
  form.agree = false
  submitted.value = false
}

function handleReset() {
  form.fullName = ""
  form.studentId = ""
  form.email = ""
  form.password = ""
  form.program = ""
  form.yearLevel = ""
  form.bio = ""
  form.track = ""
  form.agree = false

  submitted.value = false
}
</script>

<template>
  <div class="bg-slate-100 py-10 px-4 min-h-screen">
    <div class="mx-auto max-w-4xl">
      <div class="overflow-hidden rounded-2xl bg-white shadow-lg ring-1 ring-slate-200">
        <div class="border-b border-slate-200 bg-slate-50 px-6 py-5">
          <p class="text-sm font-medium text-blue-600">Hands-on Lab</p>
          <h1 class="text-2xl font-bold text-slate-900 mt-1">Student Workshop Registration Form</h1>
          <p class="mt-2 text-sm text-slate-600">Practice styling form controls, focus states, and validation feedback
            with
            Vue.js and Tailwind CSS</p>
        </div>

        <form class="p-6 md:p-8 gap-2 flex flex-col" @submit.prevent="handleSubmit" action="" novalidate>
          <!-- two column on desktop one column on mobile -->
          <div class="grid grid-cols-1 gap-y-3 gap-x-6 md:grid-cols-2">
            <BaseInput label="Full Name" placeholder="Enter your full name" :error-text="errors.fullName"
              type="text" v-model="form.fullName" :submitted="submitted"/>
            <BaseInput label="Student ID" placeholder="e.g. 6601234567" :error-text="errors.studentId"
              type="number" v-model="form.studentId" :submitted="submitted"/>
            <BaseInput label="Email" placeholder="yourname@example.com" :error-text="errors.email" type="email" 
            v-model="form.email" :submitted="submitted"/>
            <BaseInput label="Password" placeholder="At least 8 characters" :error-text="errors.password"
              type="password" v-model="form.password" :submitted="submitted"/>
            <BaseSelect label="Program / Major" :error-text="errors.program"
              default-option="Select your program" :select-option=programOptions v-model="form.program" :submitted="submitted"/>
            <BaseSelect label="Workshop Track" :error-text="errors.track"
              default-option="Select a track" :select-option=trackOptions v-model="form.track" :submitted="submitted"/>
          </div>
          <!-- year level -->
          <BaseRadioGroup label="Year level" :radio-option=yearOptions :error-text="errors.yearLevel" v-model="form.yearLevel" :submitted="submitted"/>

          <!-- short Bio -->
          <BaseTextarea label="Short Bio" palcehoder="Tell us about your interests..." v-model="form.bio" />

          <div class="flex justify-between text-slate-400 mb-3">
            <p>Optional: briefly describe your interests or previous experience.</p>
            <p>{{ }} <span> / </span>{{ maxTextAreaLangth }}</p>
          </div>

          <BaseCheckbox
            label="I confirm that the information provided is correct and I agree to paticipate in the workshop activities." error-text="errors.agree" v-model="form.agree"/>

          <div class="flex flex-col gap-3 border-t border-slate-200 pt-6 sm:flex-row sm:justify-between ">
            <p class="text-sm text-slate-500 font-bold">
              <span class="text-sm text-slate-700">Tip:</span>
              Try submitting with empty fields to test validation feedback.
            </p>

            <button type="reset"
              class="inline-flex items-center justify-center rounded-lg px-5 py-2.5 text-sm font-semibold text-slate-700 border-2 border-slate-200 cursor-pointer ml-auto"
              @click="handleReset">Reset
              Form</button>
            <button type="submit" :disabled="!form.agree"
              class="cursor-pointer inline-flex items-center justify-center rounded-lg bg-blue-600 px-5 py-2.5 text-sm font-semibold text-white shadow-sm transition
               hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 active:scale-[0.99] disabled:cursor-not-allowed disabled:bg-slate-300 "
               @click="handleSubmit">Submit
              Registration</button>
          </div>
        </form>

      </div>
    </div>

  </div>


</template>

<style scoped></style>
