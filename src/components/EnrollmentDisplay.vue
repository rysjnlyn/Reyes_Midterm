<script setup>

const name = ref('')
const studentId = ref('')
const email = ref('')
const course = ref('')
const yearLevel = ref('')
const confirmation = ref('')
const reason= ref('')

function show() {
    alert('Successfully Enrolled!');
}
</script>

<template>
    <form @submit.prevent="show">
        <input v-model="name" name="text" placeholder="Enter your name: "/>
        <input v-model="studentId" type="text" placeholder="Enter your ID: "/>
        <input v-model="email" type="email" placeholder="Enter your email: "/>
        <input v-model="course" type="text" placeholder="Enter your course: "/>
        <input v-model="yearLevel" type="number" placeholder="Enter your year level: "/>
        <input v-model="confirmation" name="text" placeholder="Confirmation: "/>
        <textarea v-model="reason" type = "text" placeholder="What's your reason for enrolling?"></textarea>
    </form>

    <h1>Name: {{ name }}</h1>
    <p>Student Id: {{ studentId }}</p>
    <p>Email: {{ email }}</p>
    <p>Course: {{ course }}</p>
    <p>Year Level: {{ yearLevel }}</p>
    <p>Confirmation: {{ confirmation }}</p>
    <p>Reason: {{ reason }}</p>
</template>
