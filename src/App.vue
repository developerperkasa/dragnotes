<template>
  <div id="app" :class="{ 'dark-mode': isDarkMode }">
    <aside class="sidebar">
      <div class="logo">DragNotes.</div>
      <div class="theme-toggle">
        <label class="switch" :title="isDarkMode ? 'Aktifkan Mode Terang' : 'Aktifkan Mode Gelap'">
          <input type="checkbox" v-model="isDarkMode" @change="toggleDarkMode">
          <span class="slider round"></span>
        </label>
      </div>
    </aside>

    <main class="content-container">
      <p class="tagline">Kelola Tugas dengan Efisien, Fokus, dan Tuntas.</p>
      <div class="board-container">
        <div class="board">
          <div
            v-for="column in columns"
            :key="column.id"
            class="column"
            @drop="onDrop($event, column.id)"
            @dragover.prevent
            @dragenter.prevent
          >
            <div class="column-header">
              <h3>{{ column.title }}</h3>
              <span class="item-count">{{ getItemsInColumn(column.id).length }}</span>
            </div>
            <div class="column-content">
              <div
                v-for="item in getItemsInColumn(column.id)"
                :key="item.id"
                class="card"
                :class="`card-${item.color}`"
                draggable="true"
                @dragstart="startDrag($event, item)"
              >
                <div class="card-content-wrapper">
                    <div class="card-header" @click="toggleDescription(item.id)">
                      <p class="card-title">{{ item.title }}</p>
                      <div class="card-toggle-icon">
                        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="feather" :class="{ 'rotate-icon': item.showDescription }"><polyline points="6 9 12 15 18 9"></polyline></svg>
                      </div>
                    </div>
                    <p class="card-description" v-if="item.showDescription">{{ item.description }}</p>
                </div>
                <button
                  class="delete-btn"
                  @click.stop="deleteItem(item.id)"
                  title="Hapus item"
                >
                  &times;
                </button>
              </div>
            </div>
            <div class="add-item-section">
              <div v-if="!column.showingAddForm" class="add-item-btn" @click="showAddForm(column.id)">
                <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="feather feather-plus"><line x1="12" y1="5" x2="12" y2="19"></line><line x1="5" y1="12" x2="19" y2="12"></line></svg>
                <span>Tambahkan kartu</span>
              </div>
              <div v-else class="add-item-form">
                <input
                  v-model="column.newItemTitle"
                  type="text"
                  placeholder="Masukkan judul untuk kartu ini..."
                  class="add-item-input"
                  @keyup.enter="addItem(column.id)"
                  :ref="el => { if (column.id === focusedColumnId) addItemInput = el }"
                />
                <textarea
                  v-model="column.newItemDescription"
                  placeholder="Masukkan deskripsi (opsional)"
                  class="add-item-textarea"
                  rows="2"
                ></textarea>
                <div class="add-item-actions">
                  <button
                    class="add-btn"
                    @click="addItem(column.id)"
                  >
                    Tambah Kartu
                  </button>
                  <button
                    class="cancel-btn"
                    @click="hideAddForm(column.id)"
                  >
                    Batal
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<script>
import { ref, onMounted, nextTick } from 'vue';

export default {
  setup() {
    const columns = ref([
      {
        id: 1,
        title: 'To Do',
        showingAddForm: false,
        newItemTitle: '',
        newItemDescription: ''
      },
      {
        id: 2,
        title: 'In Progress',
        showingAddForm: false,
        newItemTitle: '',
        newItemDescription: ''
      },
      {
        id: 3,
        title: 'Done',
        showingAddForm: false,
        newItemTitle: '',
        newItemDescription: ''
      }
    ]);

    const items = ref([]);
    const addItemInput = ref(null);
    const focusedColumnId = ref(null);
    const isDarkMode = ref(false);

    onMounted(() => {
      loadFromLocalStorage();
      loadThemePreference();
    });

    const loadThemePreference = () => {
      const savedTheme = localStorage.getItem('dragNotesTheme');
      if (savedTheme) {
        isDarkMode.value = savedTheme === 'dark';
      }
    };

    const toggleDarkMode = () => {
      localStorage.setItem('dragNotesTheme', isDarkMode.value ? 'dark' : 'light');
    };

    const loadFromLocalStorage = () => {
      const savedItems = localStorage.getItem('dragNotesItems');
      if (savedItems) {
        items.value = JSON.parse(savedItems);
        items.value.forEach(item => {
          if (item.showDescription === undefined) {
            item.showDescription = false;
          }
        });
      } else {
        items.value = [
          { id: 1, title: 'Pelajari Vue.js', description: 'Pelajari Composition API', list: 1, color: 'blue', showDescription: false },
          { id: 2, title: 'Buat Proyek', description: 'Buat aplikasi drag and drop', list: 1, color: 'green', showDescription: false },
          { id: 3, title: 'Tulis Tes', description: 'Tambahkan unit tests', list: 2, color: 'purple', showDescription: false },
          { id: 4, title: 'Deploy Aplikasi', description: 'Deploy ke produksi', list: 3, color: 'orange', showDescription: false },
          { id: 5, title: 'Review Kode', description: 'Review kode tim', list: 2, color: 'red', showDescription: false },
        ];
        saveToLocalStorage();
      }
    };

    const saveToLocalStorage = () => {
      localStorage.setItem('dragNotesItems', JSON.stringify(items.value));
    };

    const getItemsInColumn = (columnId) => {
      return items.value.filter(item => item.list === columnId);
    };

    const startDrag = (event, item) => {
      event.dataTransfer.dropEffect = 'move';
      event.dataTransfer.effectAllowed = 'move';
      event.dataTransfer.setData('itemID', item.id);
    };

    const onDrop = (event, columnId) => {
      const itemID = parseInt(event.dataTransfer.getData('itemID'));
      const item = items.value.find(item => item.id === itemID);
      if (item) {
        item.list = columnId;
        saveToLocalStorage();
      }
    };

    const showAddForm = (columnId) => {
      const column = columns.value.find(col => col.id === columnId);
      if (column) {
        column.showingAddForm = true;
        column.newItemTitle = '';
        column.newItemDescription = '';
        focusedColumnId.value = columnId;
        nextTick(() => {
          if (addItemInput.value) {
            addItemInput.value.focus();
          }
        });
      }
    };

    const hideAddForm = (columnId) => {
      const column = columns.value.find(col => col.id === columnId);
      if (column) {
        column.showingAddForm = false;
        column.newItemTitle = '';
        column.newItemDescription = '';
        focusedColumnId.value = null;
      }
    };

    const addItem = (columnId) => {
      const column = columns.value.find(col => col.id === columnId);
      if (column && column.newItemTitle.trim()) {
        const newItem = {
          id: Date.now(),
          title: column.newItemTitle.trim(),
          description: column.newItemDescription.trim(),
          list: columnId,
          color: getRandomColor(),
          showDescription: false
        };

        items.value.push(newItem);
        saveToLocalStorage();
        hideAddForm(columnId);
      }
    };

    const deleteItem = (itemId) => {
      const index = items.value.findIndex(item => item.id === itemId);
      if (index > -1) {
        items.value.splice(index, 1);
        saveToLocalStorage();
      }
    };

    const toggleDescription = (itemId) => {
      const item = items.value.find(item => item.id === itemId);
      if (item) {
        item.showDescription = !item.showDescription;
      }
    };

    const getRandomColor = () => {
      const colors = ['blue', 'green', 'purple', 'orange', 'red', 'teal', 'pink'];
      return colors[Math.floor(Math.random() * colors.length)];
    };

    return {
      columns,
      items,
      addItemInput,
      focusedColumnId,
      getItemsInColumn,
      startDrag,
      onDrop,
      showAddForm,
      hideAddForm,
      addItem,
      deleteItem,
      toggleDescription,
      isDarkMode,
      toggleDarkMode
    };
  }
};
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');

:root {
  --sidebar-width: 250px;
  --primary-bg: #F8F8F8;
  --secondary-bg: #F0F2F5;
  --surface-color: #FFFFFF;
  --sidebar-bg: #1e8435;
  --text-color: #333333;
  --text-secondary: #666666;
  --border-color: #E0E0E0;
  --accent-color: #28a745;
  --accent-hover: #1e8435;
  --delete-color: #dc3545;
  --switch-bg: #ccc;
  --switch-bg-checked: #28a745;
  --switch-slider: #fff;
  --sidebar-logo-color: #FFFFFF;
}

/* Palet warna untuk Dark Mode */
.dark-mode {
  --primary-bg: #121212;
  --secondary-bg: #1F1F1F;
  --surface-color: #2D2D2D;
  --sidebar-bg: #1e8435;
  --text-color: #E0E0E0;
  --text-secondary: #AAAAAA;
  --border-color: #3C3C3C;
  --accent-color: #4CAF50;
  --accent-hover: #1e8435;
  --switch-bg: #444;
  --switch-bg-checked: #4CAF50;
  --switch-slider: #fff;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol';
  background-color: var(--primary-bg);
  color: var(--text-color);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  transition: background-color 0.3s ease;
}

#app {
  display: grid;
  grid-template-columns: var(--sidebar-width) 1fr;
  min-height: 100vh;
  width: 100vw;
}

.sidebar {
  grid-column: 1 / 2;
  background-color: var(--sidebar-bg);
  border-right: 1px solid var(--border-color);
  padding: 2rem;
  display: flex;
  flex-direction: column;
  position: relative;
  overflow: hidden;
  transition: background-color 0.3s ease, box-shadow 0.3s ease;
  background-image: linear-gradient(135deg, rgba(0, 0, 0, 0.01) 15%, transparent 15%, transparent 50%, rgba(0, 0, 0, 0.01) 50%, rgba(0, 0, 0, 0.01) 65%, transparent 65%, transparent);
  background-size: 30px 30px;
  animation: move-stripes 3s linear infinite;
}

.sidebar::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: inherit;
    z-index: -1;
}

@keyframes move-stripes {
  from {
    background-position: 0 0;
  }
  to {
    background-position: 30px 30px;
  }
}

.sidebar:hover {
    background-color: var(--accent-hover);
    box-shadow: 2px 0 15px rgba(0,0,0,0.2);
}

.logo {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--sidebar-logo-color);
  position: relative;
  z-index: 1;
}

.theme-toggle {
  margin-top: auto;
  display: flex;
  justify-content: center;
  align-items: center;
  position: relative;
  z-index: 1;
}

/* Gaya untuk saklar (switch) */
.switch {
  position: relative;
  display: inline-block;
  width: 60px;
  height: 34px;
}

.switch input {
  opacity: 0;
  width: 0;
  height: 0;
}

.slider {
  position: absolute;
  cursor: pointer;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: var(--switch-bg);
  transition: .4s;
}

.slider:before {
  position: absolute;
  content: "";
  height: 26px;
  width: 26px;
  left: 4px;
  bottom: 4px;
  background-color: var(--switch-slider);
  transition: .4s;
}

input:checked + .slider {
  background-color: var(--switch-bg-checked);
}

input:focus + .slider {
  box-shadow: 0 0 1px var(--switch-bg-checked);
}

input:checked + .slider:before {
  transform: translateX(26px);
}

.slider.round {
  border-radius: 34px;
}

.slider.round:before {
  border-radius: 50%;
}

.content-container {
  grid-column: 2 / 3;
  padding: 2rem;
  background-color: var(--primary-bg);
  transition: background-color 0.3s ease;
}

.tagline {
  font-size: 1rem;
  color: var(--text-secondary);
  margin-bottom: 2rem;
}

.board-container {
  width: 100%;
  overflow-x: auto;
}

.board {
  display: flex;
  gap: 1.5rem;
  min-height: calc(100vh - 10rem);
  align-items: flex-start;
  padding-bottom: 1rem;
}

.column {
  background-color: var(--secondary-bg);
  border-radius: 8px;
  box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
  flex-shrink: 0;
  min-width: 320px;
  max-width: 320px;
  display: flex;
  flex-direction: column;
  transition: box-shadow 0.2s ease, background-color 0.3s ease;
}

.column:hover {
  box-shadow: 0 6px 15px rgba(0, 0, 0, 0.1);
}

.column-header {
  padding: 1rem 1.25rem;
  border-bottom: 1px solid var(--border-color);
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.column-header h3 {
  font-size: 1.1rem;
  font-weight: 600;
  color: var(--text-color);
}

.item-count {
  background: var(--border-color);
  color: var(--text-secondary);
  padding: 0.2rem 0.6rem;
  border-radius: 10px;
  font-size: 0.8rem;
  font-weight: 500;
}

.column-content {
  flex: 1;
  padding: 1rem;
  min-height: 100px;
}

.card {
  background: var(--surface-color);
  border-radius: 6px;
  padding: 1rem;
  margin-bottom: 0.75rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
  cursor: grab;
  transition: transform 0.2s ease, box-shadow 0.2s ease, background-color 0.3s ease;
  position: relative;
  border-left: 4px solid;
  display: flex;
  align-items: flex-start;
  gap: 1rem;
}

.card:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.card:active {
  cursor: grabbing;
}

.card-blue { border-left-color: #007BFF; }
.card-green { border-left-color: #28a745; }
.card-purple { border-left-color: #6f42c1; }
.card-orange { border-left-color: #fd7e14; }
.card-red { border-left-color: #dc3545; }
.card-teal { border-left-color: #20c997; }
.card-pink { border-left-color: #e83e8c; }

.card-content-wrapper {
  flex-grow: 1;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  cursor: pointer;
}

.card-title {
  font-weight: 600;
  color: var(--text-color);
  margin-bottom: 0.25rem;
  line-height: 1.3;
  flex-grow: 1;
}

.card-description {
  color: var(--text-secondary);
  font-size: 0.85rem;
  line-height: 1.4;
  margin-top: 0.5rem;
  padding-right: 0;
  transition: max-height 0.3s ease-out, opacity 0.3s ease-out;
}

.card-toggle-icon {
  margin-left: 0.5rem;
  display: flex;
  align-items: center;
  color: var(--text-secondary);
  transition: transform 0.2s ease;
  z-index: 10;
}

.card-toggle-icon .feather {
  transition: transform 0.2s ease;
}

.card-toggle-icon .rotate-icon {
  transform: rotate(180deg);
}

.delete-btn {
  position: static;
  background: var(--delete-color);
  color: white;
  border: none;
  border-radius: 4px;
  width: 20px;
  height: 20px;
  cursor: pointer;
  font-size: 1.25rem;
  line-height: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.2s ease;
  z-index: 100;
  flex-shrink: 0;
  margin-top: 2px;
}

.card:hover .delete-btn {
  opacity: 1;
}

.delete-btn:hover {
  background: #c0392b;
}

.add-item-section {
  padding: 1rem 1.25rem;
  border-top: 1px solid var(--border-color);
}

.add-item-btn {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  color: var(--text-secondary);
  cursor: pointer;
  padding: 0.5rem;
  border-radius: 6px;
  transition: all 0.2s ease;
  font-size: 0.9rem;
}

.add-item-btn:hover {
  background: var(--border-color);
  color: var(--text-color);
}

.add-item-btn svg {
  color: var(--text-secondary);
  width: 20px;
  height: 20px;
}

.add-item-btn:hover svg {
  color: var(--accent-color);
}

.add-item-form {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.add-item-input,
.add-item-textarea {
  background: var(--surface-color);
  border: 1px solid var(--border-color);
  border-radius: 6px;
  padding: 0.75rem;
  font-size: 0.9rem;
  color: var(--text-color);
  transition: border-color 0.2s ease, background-color 0.3s ease;
  font-family: inherit;
}

.add-item-input::placeholder,
.add-item-textarea::placeholder {
  color: var(--text-secondary);
}

.add-item-input:focus,
.add-item-textarea:focus {
  outline: none;
  border-color: var(--accent-color);
  box-shadow: 0 0 0 2px rgba(40, 167, 69, 0.2);
}

.add-item-textarea {
  resize: vertical;
  min-height: 80px;
}

.add-item-actions {
  display: flex;
  gap: 0.5rem;
  margin-top: 0.25rem;
}

.add-btn,
.cancel-btn {
  padding: 0.75rem 1rem;
  border: none;
  border-radius: 6px;
  font-size: 0.9rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.add-btn {
  background: var(--accent-color);
  color: white;
}

.add-btn:hover {
  background: var(--accent-hover);
}

.cancel-btn {
  background: var(--border-color);
  color: var(--text-color);
}

.cancel-btn:hover {
  background: #C0C0C0;
}

.column.drag-over {
  box-shadow: 0 0 0 2px var(--accent-color);
}

.card.dragging {
  opacity: 0.7;
  transform: scale(0.98);
}

/* Responsif untuk layar kecil (mobile/tablet) */
@media (max-width: 900px) {
  #app {
    grid-template-columns: 1fr;
  }

  .sidebar {
    display: none;
  }

  .content-container {
    padding: 1.5rem;
  }

  .board {
    flex-direction: column;
    align-items: center;
    gap: 1.5rem; /* Menyesuaikan jarak antar kolom */
  }

  .column {
    min-width: 90%; /* Menggunakan 90% lebar layar agar ada sedikit margin */
    max-width: 600px;
    margin: 0 auto; /* Menengahkan kolom */
  }
}
</style>