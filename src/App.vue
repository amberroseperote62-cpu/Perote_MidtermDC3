<script setup>
import EventForm from './components/EventForm.vue'
import EventDisplay from './components/EventDisplay.vue'

function handleNotify(message) {
  console.log(message)
}

function handleEventDetailsUpdate(newField, newParticipantName, newStudentID, newEmail, newEvent, newAttendance, newConfirmation, newPurpose) {
  console.log('Updated Event Details:', {
    field: newField,
    participantName: newParticipantName,
    studentID: newStudentID,
    email: newEmail,
    event: newEvent,
    attendance: newAttendance,
    confirmation: newConfirmation,
    purpose: newPurpose
  })
}


// import HelloWorld from './components/HelloWorld.vue'
</script>

<template>
  <!-- <HelloWorld /> -->

     <h4>Event Display</h4>
    <EventDisplay name="Alice" studentID="123456" email="not@gmail.com" event="Conference" attendance={true} confirmed={true} purpose="Networking" />
    <hr></hr>

    <h4>Event Form</h4>
    <EventForm field="Science" participant="Bob" StudentID="789012" email="bob@gmail.com" event="Workshop" attendance={true} confirmation={true} purpose="ToLearn" />
    <hr></hr>
</template>
