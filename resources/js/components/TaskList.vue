<template>
    <div>
        <div v-for="task in tasks" :key="task.id" class="task-card">
            <div>
                <h3 class="card-title">{{ task.title }}</h3>

                <p class="card-text mb-2">{{ task.description }}</p>

                <div class="small text-muted mb-2">
                    <p class="mb-1"><strong>Status:</strong> {{ task.status }}</p>
                    <p class="mb-0"><strong>Due:</strong> {{ task.due_date }}</p>
                </div>

                <div class="mt-2">
                    <button class="btn btn-warning" @click="$emit('edit-task', task)">Edit</button>
                    <button class="btn btn-danger ml-2" @click="deleteTask(task.id)">Delete</button>
                </div>
            </div>
        </div>
    </div>
</template>

<script>
import axios from 'axios'

export default {
    props: {
        tasks: {
            type: Array,
            required: true
        }
    },

    emits: ['task-deleted', 'edit-task'],

    methods: {
        async deleteTask(id) {
            if (!confirm('Are you sure you want to delete this task?')) return

            await axios.delete(`/api/tasks/${id}`)
            this.$emit('task-deleted')
        }
    }
}
</script>
