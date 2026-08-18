<script setup>
const props = defineProps({

    user: {
        type: Object,
        required: true
    }
})
</script>

<template>
    <div> 
        <h2>Enrollment Form</h2>

        <form>
            <div>
                <h2>Child Component</h2>
            </div>
        </form>

        <div>
            <label>Student Name:</label>
            <input type = "text" :value = "props.user.name"/>
        </div>

        <div>
            <label>Student ID:</label>
            <input type = "text" :value = "props.user.id"/>
        </div>

        <div>
            <label>Email:</label>
            <input type = "email" :value = "props.user.email"/>
        </div>

        <div>
            <label>Course:</label>
            <input type = "text" :value = "props.user.course"/>
        </div>

        <div>
            <label>Year Level:</label>
            <input type = "number" :value = "props.user.level"/>
        </div>

        <div>
            <label>Enrollment Confirmation:</label>
            <input type = "text" :value = "props.user.corfirmation"/>
        </div>

        <div>
            <label>Reason for Enrollment:</label>
            <input type = "text" :value = "props.user.reason"/>
        </div>
    </div>
</template>

