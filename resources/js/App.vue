<template>
    <div class="container">
        <h1>Task Manager</h1>

        <!-- Filters -->
        <div class="mb-3" style="display:flex;gap:8px;align-items:center;">
            <input v-model="filterName" placeholder="Search by title" style="padding:6px;" />

            <select v-model="filterStatus" style="padding:6px;">
                <option value="all">All statuses</option>
                <option value="pending">Pending</option>
                <option value="inprogress">In Progress</option>
                <option value="completed">Completed</option>
            </select>

            <button @click="applyFilters" style="padding:6px 10px;">Filter</button>
            <button @click="clearFilters" style="padding:6px 10px;">Clear</button>
        </div>

        <TaskForm :edit-task="editTask" @task-saved="handleSaved" />
        <TaskList :tasks="tasks" @task-deleted="fetchTasks" @edit-task="handleEdit" />

        <nav class="pagination" v-if="meta" aria-label="Tasks pagination">
            <button class="page-link" :class="{disabled: !links.prev}" :disabled="!links.prev" @click="fetchTasks(meta.current_page - 1)">Previous</button>

            <ul class="page-list">
                <li v-for="page in pages" :key="page" class="page-item">
                    <button class="page-link" :class="{ active: page === meta.current_page }" @click="fetchTasks(page)">{{ page }}</button>
                </li>
            </ul>

            <button class="page-link" :class="{disabled: !links.next}" :disabled="!links.next" @click="fetchTasks(meta.current_page + 1)">Next</button>
        </nav>
    </div>
</template>

<script>
import axios from 'axios'
import TaskForm from './components/TaskForm.vue'
import TaskList from './components/TaskList.vue'

export default {
    components: {
        TaskForm,
        TaskList
    },

    data() {
        return {
            tasks: [],
            editTask: null,
            meta: null,
            links: {},
            filterName: '',
            filterStatus: 'all'
        }
    },

    computed: {
        pages() {
            if (!this.meta) return [];
            return Array.from({ length: this.meta.last_page }, (_, i) => i + 1);
        }
    },

    methods: {
        async fetchTasks(page = 1) {
            const params = { page };
            if (this.filterName) params.search = this.filterName;
            if (this.filterStatus && this.filterStatus !== 'all') params.status = this.filterStatus;

            const response = await axios.get('/api/tasks', { params })
            this.tasks = response.data.data
            this.meta = response.data.meta
            this.links = response.data.links || {}
        },

        handleEdit(task) {
            this.editTask = task
        },

        handleSaved() {
            this.fetchTasks(this.meta ? this.meta.current_page : 1)
            this.editTask = null
        },

        applyFilters() {
            this.fetchTasks(1)
        },

        clearFilters() {
            this.filterName = ''
            this.filterStatus = 'all'
            this.fetchTasks(1)
        }
    },

    mounted() {
        this.fetchTasks()
    }
}
</script>
