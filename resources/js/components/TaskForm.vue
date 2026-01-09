<template>
    <form class="task-form" @submit.prevent="submit">
        <h2 class="h5 mb-3">{{ editMode ? 'Edit Task' : 'Create Task' }}</h2>

        <div v-if="generalError" class="error-msg">{{ generalError }}</div>

        <div class="mb-3">
            <input v-model="form.title" placeholder="Title" class="input" @input="clearErrors('title')" />
            <div v-if="errors.title" class="error-msg">{{ errors.title[0] }}</div>
        </div>

        <div class="mb-3">
            <textarea v-model="form.description" placeholder="Description" rows="3" class="input" @input="clearErrors('description')"></textarea>
            <div v-if="errors.description" class="error-msg">{{ errors.description[0] }}</div>
        </div>

        <div class="mb-3">
            <input type="date" v-model="form.due_date" class="input" @input="clearErrors('due_date')" />
            <div v-if="errors.due_date" class="error-msg">{{ errors.due_date[0] }}</div>
        </div>

        <div class="mb-3">
            <select v-model="form.status" class="select" @change="clearErrors('status')">
                <option value="pending">Pending</option>
                <option value="inprogress">In Progress</option>
                <option value="completed">Completed</option>
            </select>
            <div v-if="errors.status" class="error-msg">{{ errors.status[0] }}</div>
        </div>

        <button type="submit" class="btn btn-primary mt-3">{{ editMode ? 'Update Task' : 'Create Task' }}</button>
    </form>
</template>

<script>
import axios from 'axios'

export default {
    props: {
        editTask: Object
    },

    emits: ['task-saved'],

    data() {
        return {
            editMode: false,
            editId: null,
            form: {
                title: '',
                description: '',
                due_date: '',
                status: 'pending'
            },
            errors: {},
            generalError: null
        }
    },

    watch: {
        editTask: {
            immediate: true,
            handler(task) {
                if (task) {
                    this.editMode = true
                    this.editId = task.id
                    this.form = { ...task }
                    this.errors = {}
                    this.generalError = null
                }
            }
        }
    },

    methods: {
        async submit() {
            try {
                if (this.editMode) {
                    await axios.put(`/api/tasks/${this.editId}`, this.form)
                } else {
                    await axios.post('/api/tasks', this.form)
                }

                this.reset()
                this.$emit('task-saved')
            } catch (err) {
                if (err.response && err.response.status === 422) {
                    this.errors = err.response.data.errors || {}
                } else {
                    this.generalError = err.response?.data?.message || 'An error occurred.'
                    console.error(err)
                }
            }
        },

        reset() {
            this.editMode = false
            this.editId = null
            this.form = {
                title: '',
                description: '',
                due_date: '',
                status: 'pending'
            }
            this.errors = {}
            this.generalError = null
        },

        clearErrors(field) {
            if (field) {
                delete this.errors[field]
            } else {
                this.errors = {}
            }
            this.generalError = null
        }
    }
}
</script>
