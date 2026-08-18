<script setup>
import ref from 'vue'
const emit = defineEmits(['notify'])

function anyeong() {
  emit('notify', 'Hello from EventDis.vue!')
}


const field = ref('')
const pareticipantName = ref('')
const studentID = ref('')
const email = ref('')
const event = ref('')
const attendance = ref(false)
const confirmation = ref(false)
const purpose = ref('')

function updateEventDetails(newField, newParticipantName, newStudentID, newEmail, newEvent, newAttendance, newConfirmation, newPurpose) {
  field.value = newField
  participantName.value = newParticipantName
  studentID.value = newStudentID
  email.value = newEmail
  event.value = newEvent
  attendance.value = newAttendance
  confirmation.value = newConfirmation
  purpose.value = newPurpose
}

</script>

<template>
    <form @submit.prevent="updateEventDetails(field, participantName, studentID, email, event, attendance, confirmation, purpose)">
        <input v-model="field" placeholder="Field" />
        <input v-model="participantName" placeholder="Participant Name" />
        <input v-model="studentID" placeholder="Student ID" />
        <input v-model="email" placeholder="Email" />
        <input v-model="event" placeholder="Event" />
        <input type="checkbox" v-model="attendance" /> Attendance
        <input type="checkbox" v-model="confirmation" /> Confirmation
        <input v-model="purpose" placeholder="Purpose" />
        <button type="submit">Update Event Details</button>
    </form>


    <div>
    <h4>Event Display</h4>
    <p>Field: {{ field }}</p>
    <p>Participant Name: {{ participantName }}</p>
    <p>Student ID: {{ studentID }}</p>
    <p>Email: {{ email }}</p>
    <p>Event: {{ event }}</p>
    <p>Attendance: {{ attendance }}</p>
    <p>Confirmation: {{ confirmation }}</p>
    <p>Purpose: {{ purpose }}</p>
    </div>
</template>

  