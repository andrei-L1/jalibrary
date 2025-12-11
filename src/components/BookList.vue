<template>
  <div>
    <!-- List & states -->
    <ion-list>
      <!-- Loading state -->
      <div v-if="loading" class="ion-padding">
        Loading books...
      </div>

      <!-- Error state -->
      <div v-else-if="error" class="ion-padding">
        Error: {{ error }}
      </div>

      <!-- Books list -->
      <template v-else>
        <ion-item-sliding v-for="book in books" :key="book.id">
          <ion-item button @click="openEdit(book)">
            <ion-label>
              <h2>{{ book.title }}</h2>
              <p>Author: {{ book.author }}</p>
              <p>
                Status:
                <strong>
                  {{ book.isAvailable ? "Available" : "Borrowed" }}
                </strong>
              </p>
            </ion-label>

            <ion-buttons slot="end">
              <ion-button
                fill="clear"
                color="medium"
                @click.stop="openEdit(book)"
              >
                <ion-icon :icon="createOutline" slot="icon-only" />
              </ion-button>
              <ion-button
                fill="clear"
                color="danger"
                @click.stop="confirmDelete(book)"
              >
                <ion-icon :icon="trashOutline" slot="icon-only" />
              </ion-button>
            </ion-buttons>
          </ion-item>

          <ion-item-options side="end">
            <ion-item-option color="primary" @click="openEdit(book)">
              <ion-icon :icon="createOutline" slot="icon-only" />
            </ion-item-option>
            <ion-item-option color="danger" @click="confirmDelete(book)">
              <ion-icon :icon="trashOutline" slot="icon-only" />
            </ion-item-option>
          </ion-item-options>
        </ion-item-sliding>

        <ion-item v-if="books.length === 0">
          <ion-label>No books found.</ion-label>
        </ion-item>
      </template>
    </ion-list>

    <!-- Add/Edit Modal -->
    <ion-modal :is-open="showModal" @did-dismiss="closeModal">
      <ion-header>
        <ion-toolbar>
          <ion-title>{{ isEditing ? "Edit Book" : "Add Book" }}</ion-title>
          <ion-buttons slot="end">
            <ion-button @click="closeModal">Close</ion-button>
          </ion-buttons>
        </ion-toolbar>
      </ion-header>

      <ion-content class="ion-padding">
        <ion-list>
          <ion-item>
            <ion-input
              label="Title"
              label-placement="stacked"
              v-model="form.title"
              placeholder="Enter title"
            />
          </ion-item>

          <ion-item>
            <ion-input
              label="Author"
              label-placement="stacked"
              v-model="form.author"
              placeholder="Enter author"
            />
          </ion-item>

          <ion-item>
            <ion-toggle
              v-model="form.isAvailable"
              justify="space-between"
            >
              Available
            </ion-toggle>
          </ion-item>
        </ion-list>

        <ion-button
          expand="block"
          class="ion-margin-top"
          @click="saveBook"
          :disabled="saving"
        >
          {{ saving ? "Saving..." : (isEditing ? "Update Book" : "Add Book") }}
        </ion-button>
      </ion-content>
    </ion-modal>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from "vue";
import {
  IonList,
  IonItem,
  IonLabel,
  IonIcon,
  IonModal,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonButtons,
  IonButton,
  IonContent,
  IonInput,
  IonToggle,
  IonItemSliding,
  IonItemOptions,
  IonItemOption,
} from "@ionic/vue";
import { createOutline, trashOutline } from "ionicons/icons";
import { getBooks, addBook, updateBook, deleteBook } from "@/services/BookService";

interface Book {
  id: number;
  title: string;
  author: string;
  isAvailable: number | boolean | string;
}

const books = ref<Book[]>([]);
const loading = ref(true);
const error = ref<string | null>(null);

const showModal = ref(false);
const isEditing = ref(false);
const saving = ref(false);

const form = ref<{
  id: number | null;
  title: string;
  author: string;
  isAvailable: boolean;
}>({
  id: null,
  title: "",
  author: "",
  isAvailable: true,
});

function normalizeBook(book: Book): Book {
  // Ensure isAvailable is a boolean for UI correctness
  const available =
    book.isAvailable === true ||
    book.isAvailable === 1 ||
    book.isAvailable === "1";

  return {
    ...book,
    isAvailable: available,
  };
}

async function loadBooks() {
  loading.value = true;
  error.value = null;
  try {
    const data = await getBooks();
    books.value = data.map((b: Book) => normalizeBook(b));
  } catch (err: any) {
    console.error(err);
    error.value = err?.message || "Failed to load books.";
  } finally {
    loading.value = false;
  }
}

function openAdd() {
  isEditing.value = false;
  form.value = {
    id: null,
    title: "",
    author: "",
    isAvailable: true,
  };
  showModal.value = true;
}

function openEdit(book: Book) {
  isEditing.value = true;
  form.value = {
    id: book.id,
    title: book.title,
    author: book.author,
    isAvailable: normalizeBook(book).isAvailable as boolean,
  };
  showModal.value = true;
}

function closeModal() {
  showModal.value = false;
}

async function saveBook() {
  if (!form.value.title.trim() || !form.value.author.trim()) {
    alert("Title and author are required.");
    return;
  }

  saving.value = true;
  try {
    const payload = {
      id: form.value.id,
      title: form.value.title.trim(),
      author: form.value.author.trim(),
      isAvailable: form.value.isAvailable ? 1 : 0,
    };

    if (isEditing.value && form.value.id != null) {
      await updateBook(payload);
    } else {
      await addBook(payload);
    }

    await loadBooks();
    closeModal();
  } catch (err: any) {
    console.error(err);
    alert(err?.message || "Failed to save book.");
  } finally {
    saving.value = false;
  }
}

async function confirmDelete(book: Book) {
  const ok = window.confirm(`Delete "${book.title}" by ${book.author}?`);
  if (!ok) return;

  try {
    await deleteBook(book.id);
    await loadBooks();
  } catch (err: any) {
    console.error(err);
    alert(err?.message || "Failed to delete book.");
  }
}

onMounted(() => {
  loadBooks();
});

defineExpose({
  openAdd,
});
</script>
