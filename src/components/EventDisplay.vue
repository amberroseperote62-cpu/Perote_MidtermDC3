<script setup>
import { defineProps } from 'vue'
defineProps({
  name: String,
  studentID: String,
  email: String,
  event: String,
  attendance: Boolean,
  confirmed: Boolean,
  purpose: String,



})

</script>

<template>
 <form @submit.prevent>
    <input v-model="name" placeholder="Name" />
    <input v-model="studentID" placeholder="Student ID" />
    <input v-model="email" placeholder="Email" />
    <input v-model="event" placeholder="Event" />
    <input type="checkbox" v-model="attendance" /> Attendance
    <input type="checkbox" v-model="confirmed" /> Confirmed
    <input v-model="purpose" placeholder="Purpose" />
    <button type="submit">Submit</button>
  </form>
  <div>
    <p>Name: {{ name }}</p>
    <p>StudentID: {{ studentID }}</p>
    <p>Email: {{ email }}</p>
    <p>Event: {{ event }}</p>
    <p>Attendance: {{ attendance }}</p>
    <p>Confirmed: {{ confirmed }}</p>
    <p>Purpose: {{ purpose }}</p>
  </div>
</template>

