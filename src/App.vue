<script setup>
import { ref, onMounted, watch } from 'vue'

const nuevaTarea = ref('')
const tareas = ref([])

// Cargar tareas del localStorage
onMounted(() => {
  const tareasGuardadas = localStorage.getItem('tareas')
  if (tareasGuardadas) {
    tareas.value = JSON.parse(tareasGuardadas)
  }
})

// Guardar tareas cuando cambien
watch(tareas, (nuevoValor) => {
  localStorage.setItem('tareas', JSON.stringify(nuevoValor))
}, { deep: true })

function agregarTarea() {
  if (nuevaTarea.value.trim() === '') return
  tareas.value.push({ id: Date.now(), texto: nuevaTarea.value })
  nuevaTarea.value = ''
}

function eliminarTarea(id) {
  tareas.value = tareas.value.filter(tarea => tarea.id !== id)
}
</script>

<template>
 <div class="app-container">
   <div class="task-container">
     <h1>Mi Lista de Tareas</h1>

     <div class="input-group">
       <input v-model="nuevaTarea" @keyup.enter="agregarTarea"
         placeholder="Añadir nueva tarea" class="task-input">
       <button @click="agregarTarea" class="btn-agregar">Agregar</button>
     </div>

     <ul>
       <li v-for="tarea in tareas" :key="tarea.id" class="tarea-item">
         <span>{{ tarea.texto }}</span>
         <button @click="eliminarTarea(tarea.id)" class="btn-eliminar">❌</button>
       </li>
     </ul>
   </div>
 </div>
</template>

<style scoped>
.app-container {
  min-height: 100vh;
  background-color: #8b5cf6;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}

.task-container {
  background-color: white;
  border-radius: 12px;
  padding: 30px;
  width: 90%;
  max-width: 500px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

h1 {
  color: #6d28d9;
  text-align: center;
  margin-bottom: 20px;
  font-size: 2rem;
}

.input-group {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.task-input {
  flex: 1;
  padding: 8px 12px;
  border: 2px solid #e5e7eb;
  border-radius: 6px;
  font-size: 1rem;
}

.btn-agregar {
  background-color: #10b981;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 6px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.btn-agregar:hover {
  background-color: #059669;
}

li {
  list-style: none;
  padding: 12px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 8px 0;
  background-color: #f3f4f6;
  border-radius: 6px;
  transition: transform 0.2s;
}

li:hover {
  transform: translateX(5px);
}

.btn-eliminar {
  background: #ef4444;
  border: none;
  cursor: pointer;
  margin-left: 10px;
  padding: 6px 10px;
  border-radius: 4px;
  color: white;
  transition: background-color 0.3s;
}

.btn-eliminar:hover {
  background: #dc2626;
}
</style>