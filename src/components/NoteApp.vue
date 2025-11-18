<template>
  <div class="container mt-5">
    <h2>Список заметок</h2>
    <div class="mb-3">
      <label for="noteInput" class="form-label">Новая заметка</label>
      <input v-model="newNote" id="noteInput" type="text" class="form-control" />
    </div>
    <button @click="addNote" class="btn btn-primary mb-3">Добавить</button>

    <h4>Ваш план на день:</h4>
    <ul class="list-group">
      <li v-for="(note, index) in notes" :key="index" class="list-group-item">
        <input type="checkbox" v-model="note.completed" @change="saveNotes" /> {{ note.text }}
      </li>
    </ul>

    <button @click="clearNotes" class="btn btn-danger mt-3">Очистить браузер</button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      newNote: '',
      notes: JSON.parse(localStorage.getItem('notes')) || [], 
    };
  },
  methods: {
    addNote() {
      if (this.newNote) {
        this.notes.push({ text: this.newNote, completed: false });
        this.newNote = '';
        this.saveNotes();
      }
    },
    saveNotes() {
      localStorage.setItem('notes', JSON.stringify(this.notes));  
    },
    clearNotes() {
      this.notes = [];
      this.saveNotes();
    },
  },
  watch: {
    notes() {
      this.saveNotes();  
    },
  },
};
</script>

<style scoped>
.container {
  max-width: 600px;
}

.list-group-item {
  padding: 15px;
  font-size: 1.2rem;
  background-color: #f8f9fa;
  border: 1px solid #ddd;
  border-radius: 4px;
  margin-bottom: 10px;
}

.list-group-item input[type="checkbox"] {
  margin-right: 10px;
}

button {
  margin-top: 20px;
}
</style>
