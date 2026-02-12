<script setup>
import { ref, onMounted } from "vue";
import { auth, db } from "../firebase";
import { collection, query, where, getDocs } from "firebase/firestore";
import SeminarCard from "../components/SeminarCard.vue";

const seminars = ref([]);
const loading = ref(true);

onMounted(async () => {
  try {
    const q = query(
      collection(db, "seminars"),
      where("mentorId", "==", auth.currentUser.uid)
    );

    const snap = await getDocs(q);
    seminars.value = snap.docs.map(d => ({
      id: d.id,
      ...d.data(),
    }));
  } catch (err) {
    console.error("Failed to load seminars", err);
  } finally {
    loading.value = false;
  }
});
</script>

<template>
  <div class="page">
    <h1 class="title">My Diploma Topics</h1>

    <p class="subtitle">
      Manage your diploma topics and review student applications
    </p>

    <div v-if="loading" class="loading">
      Loading topics...
    </div>

    <div v-else-if="seminars.length === 0" class="empty">
      <p>You haven’t created any diploma topics yet.</p>
      <p>Click <strong>+ Create</strong> in the navigation bar to add one.</p>
    </div>

    <div v-else class="grid">
      <SeminarCard
        v-for="s in seminars"
        :key="s.id"
        :seminar="s"
      />
    </div>
  </div>
</template>

<style scoped>
.page {
  padding: 32px;
  max-width: 1200px;
  margin: 0 auto;
}

.title {
  font-size: 2rem;
  margin-bottom: 6px;
}

.subtitle {
  color: #555;
  margin-bottom: 28px;
}

.loading {
  margin-top: 40px;
  font-size: 1.1rem;
  color: #555;
}

.empty {
  margin-top: 60px;
  padding: 40px;
  text-align: center;
  border: 2px dashed #ddd;
  border-radius: 14px;
  color: #555;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 24px;
}
</style>
