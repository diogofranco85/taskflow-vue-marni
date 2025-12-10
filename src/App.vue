<template>
<div class="bg-slate-100 min-h-screen flex items-center justify-center">
  <div class="w-full max-w-md mx-auto bg-white rounded-md p-4 shadow-xs">
    <h1 class="text-2xl font-bold text-center mb-4">TaskFlow</h1>
    <div class="flex flex-col  my-4 border-b border-gray-300 pb-4">
      <p class="text-sm text-gray-500 mb-1">Criar uma nova tarefa</p>
      <div class="flex items-center gap-2">
        <input v-model="newTask" placeholder="Nova tarefa" class="text-sm w-full p-2 border border-gray-300 rounded-md" />
        <button @click="addTask" class="text-sm border border-blue-500 text-blue-500 hover:bg-blue-500 transition-colors duration-300 hover:text-white px-2 py-1 rounded-md">Adicionar</button>
      </div>
    </div>

    <div class="text-sm text-gray-500 mb-1">
      <h2 class="text-sm">Tarefas</h2>
    </div>
    <ul class="list-none">
      <li v-for="task in tasks" :key="task.id" class="flex items-center gap-2 border border-gray-300 rounded-md p-2 my-2 hover:bg-slate-100 transition-colors duration-300">
        
        <span :style="{ textDecoration: task.done ? 'line-through' : 'none' }" class="flex-1 text-sm">
          {{ task.text }}
        </span>
        <button @click="remove(task.id)" class="text-sm border border-red-500 text-red-500  transition-colors duration-300 hover:bg-red-500 hover:text-white px-2 py-1 rounded-md">Excluir</button>
      </li>
    </ul>
  <p class="text-sm text-gray-500">Total de tarefas: {{ tasks.length }}</p>
  <p class="text-sm text-gray-500 my-4">Desenvolvido por <a href="https://github.com/diogofranco85/taskflow-vue-marni" target="_blank" class="text-blue-500">Marni da Cruz</a></p>
  </div>
</div>

</template>


<style scoped>
  @reference "./styles/global.css";
 
</style>

<script setup>
import { ref, onMounted } from 'vue'

const tasks = ref([])
const newTask = ref('')

onMounted(() => {
  const saved = localStorage.getItem('tasks')
  tasks.value = saved ? JSON.parse(saved) : []
})

function save() {
  localStorage.setItem('tasks', JSON.stringify(tasks.value))
}

function addTask() {
  if (!newTask.value.trim()) {
    alert('A tarefa não pode ser vazia')
    return
  }
  const taskExists = tasks.value.some(t => t.text === newTask.value)
  if (taskExists) alert('Tarefa já existe')
  else {
    tasks.value.push({ id: Date.now(), text: newTask.value, done: false })
    newTask.value = ''
    save()
  }
}

function toggle(id) {
  const task = tasks.value.find(t => t.id === id)
  task.done = !task.done
  save()
}

function remove(id) {
  tasks.value = tasks.value.filter(t => t.id !== id)
  save()
}
</script>
