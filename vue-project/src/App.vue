<script setup>
import { ref } from 'vue'

// Similar to React useState, ref wraps a value and tracks updates reactively.
// In Vue templates, refs are auto-unwrapped, so taskInput and tasks can be used directly.
const taskInput = ref('')
const tasks = ref([])

function addTask() {
  const trimmedTask = taskInput.value.trim()

  if (!trimmedTask) {
    return
  }

  tasks.value.push({
    id: Date.now(),
    text: trimmedTask,
  })

  taskInput.value = ''
}

function deleteTask(taskId) {
  tasks.value = tasks.value.filter((task) => task.id !== taskId)
}
</script>

<template>
  <div class="app-shell">
    <section class="task-card" aria-label="Task Manager">
      <h1>Task Manager</h1>

      <div class="task-form">
        <label for="new-task" class="visually-hidden">New task</label>
        <input
          id="new-task"
          v-model="taskInput"
          type="text"
          placeholder="Type a task..."
          autocomplete="off"
          @keyup.enter="addTask"
        />
        <button type="button" class="add-btn" @click="addTask">Add Task</button>
      </div>

      <ul class="task-list" aria-live="polite">
        <li v-for="task in tasks" :key="task.id" class="task-item">
          <span>{{ task.text }}</span>
          <button type="button" class="delete-btn" @click="deleteTask(task.id)">Delete</button>
        </li>

        <li v-if="tasks.length === 0" class="empty-state">
          No tasks yet. Add your first one.
        </li>
      </ul>
    </section>
  </div>
</template>

<style scoped>
:root {
  color-scheme: dark;
}

.app-shell {
  --bg-1: #070b13;
  --bg-2: #0c1526;
  --glass: rgba(255, 255, 255, 0.08);
  --glass-border: rgba(255, 255, 255, 0.2);
  --text-main: #f5f8ff;
  --text-muted: #a8b4cb;
  --neon-cyan: #00f5ff;
  --neon-cyan-strong: #00dbe5;

  min-height: 100vh;
  padding: 1rem;
  display: grid;
  place-items: center;
  color: var(--text-main);
  background:
    radial-gradient(circle at 15% 10%, rgba(0, 245, 255, 0.16), transparent 40%),
    radial-gradient(circle at 85% 90%, rgba(0, 245, 255, 0.12), transparent 40%),
    linear-gradient(160deg, var(--bg-1), var(--bg-2));
}

.task-card {
  width: 100%;
  max-width: 720px;
  border-radius: 18px;
  border: 1px solid var(--glass-border);
  background: var(--glass);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  padding: 1rem;
  box-shadow:
    0 0 0 1px rgba(255, 255, 255, 0.04) inset,
    0 15px 40px rgba(0, 0, 0, 0.45);
}

h1 {
  margin: 0 0 1rem;
  font-size: 1.4rem;
  letter-spacing: 0.03em;
}

.task-form {
  display: grid;
  gap: 0.6rem;
  grid-template-columns: 1fr;
}

input {
  width: 100%;
  border: 1px solid rgba(255, 255, 255, 0.28);
  background: rgba(255, 255, 255, 0.04);
  color: var(--text-main);
  border-radius: 12px;
  padding: 0.75rem 0.9rem;
  font-size: 0.95rem;
  outline: none;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

input::placeholder {
  color: var(--text-muted);
}

input:focus {
  border-color: var(--neon-cyan);
  box-shadow: 0 0 0 3px rgba(0, 245, 255, 0.22);
}

button {
  border: 0;
  border-radius: 12px;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.18s ease, box-shadow 0.18s ease, background 0.18s ease;
}

.add-btn {
  background: var(--neon-cyan);
  color: #002327;
  padding: 0.75rem 0.9rem;
  box-shadow: 0 0 18px rgba(0, 245, 255, 0.35);
}

.add-btn:hover {
  background: var(--neon-cyan-strong);
  transform: translateY(-1px);
}

.add-btn:focus-visible,
.delete-btn:focus-visible {
  outline: 2px solid var(--neon-cyan);
  outline-offset: 2px;
}

.task-list {
  list-style: none;
  margin: 1rem 0 0;
  padding: 0;
  display: grid;
  gap: 0.6rem;
}

.task-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
  padding: 0.65rem 0.7rem;
  border-radius: 12px;
  border: 1px solid rgba(255, 255, 255, 0.15);
  background: rgba(255, 255, 255, 0.05);
}

.task-item span {
  overflow-wrap: anywhere;
}

.delete-btn {
  background: rgba(0, 245, 255, 0.12);
  color: var(--neon-cyan);
  border: 1px solid rgba(0, 245, 255, 0.45);
  padding: 0.45rem 0.7rem;
  flex-shrink: 0;
}

.delete-btn:hover {
  background: rgba(0, 245, 255, 0.24);
}

.empty-state {
  color: var(--text-muted);
  text-align: center;
  padding: 1rem 0.5rem;
  border: 1px dashed rgba(255, 255, 255, 0.2);
  border-radius: 12px;
}

.visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border: 0;
}

@media (min-width: 640px) {
  .app-shell {
    padding: 2rem;
  }

  .task-card {
    padding: 1.4rem;
  }

  .task-form {
    grid-template-columns: 1fr auto;
  }

  .add-btn {
    padding-inline: 1.2rem;
  }
}

@media (min-width: 1024px) {
  .app-shell {
    padding: 3rem;
    background:
      radial-gradient(circle at 10% 20%, rgba(0, 245, 255, 0.22), transparent 42%),
      radial-gradient(circle at 88% 78%, rgba(0, 245, 255, 0.18), transparent 45%),
      linear-gradient(145deg, #050810, #0d1a30 60%, #0a1426);
  }

  .task-card {
    max-width: 980px;
    padding: 2rem;
    border-radius: 22px;
  }

  h1 {
    font-size: 2rem;
    margin-bottom: 1.4rem;
  }

  .task-form {
    grid-template-columns: 1fr auto;
    gap: 0.9rem;
  }

  input {
    font-size: 1.05rem;
    padding: 0.9rem 1rem;
  }

  .add-btn {
    padding: 0.9rem 1.35rem;
    font-size: 1rem;
  }

  .task-list {
    margin-top: 1.2rem;
    gap: 0.8rem;
  }

  .task-item {
    padding: 0.85rem 1rem;
    font-size: 1.02rem;
  }
}
</style>
