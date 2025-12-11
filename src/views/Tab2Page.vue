<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Book List</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Book List</ion-title>
        </ion-toolbar>
      </ion-header>

      <!-- Reusable Component -->
      <BookList ref="bookListRef" />

      <ion-fab vertical="bottom" horizontal="end" slot="fixed">
        <ion-fab-button @click="bookListRef?.openAdd()">
          <ion-icon :icon="addOutline" />
        </ion-fab-button>
      </ion-fab>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref } from "vue";
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonFab,
  IonFabButton,
  IonIcon,
} from "@ionic/vue";
import BookList from "@/components/BookList.vue";
import { addOutline } from "ionicons/icons";

const bookListRef = ref<InstanceType<typeof BookList> | null>(null);
</script>
