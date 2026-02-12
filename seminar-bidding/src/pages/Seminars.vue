<script setup>
import { ref, onMounted, computed } from "vue";
import { db } from "../firebase";
import {
  collection,
  query,
  where,
  getDocs,
} from "firebase/firestore";
import SeminarCard from "../components/SeminarCard.vue";

const seminars = ref([]);
const loading = ref(true);
const search = ref("");

// 🔹 Load ONLY open diploma topics
onMounted(async () => {
  try {
    const q = query(
      collection(db, "seminars"),
      where("status", "==", "open")
    );

    const snap = await getDocs(q);

    seminars.value = snap.docs.map((d) => ({
      id: d.id,
      ...d.data(),
    }));
  } catch (err) {
    console.error("Error loading seminars:", err);
  } finally {
    loading.value = false;
  }
});

// 🔍 Live search by mentor name
const filteredSeminars = computed(() => {
  if (!search.value.trim()) return seminars.value;

  return seminars.value.filter((s) =>
    s.mentorName
      ?.toLowerCase()
      .includes(search.value.toLowerCase())
  );
});
</script>

<template>
  <div class="page">
    <h1>Available Diploma Topics</h1>

    <!-- 🔍 Search -->
    <input
      v-model="search"
      placeholder="Search by mentor name..."
      class="search"
    />

    <!-- ⏳ Loading -->
    <p v-if="loading">Loading diploma topics...</p>

    <!-- 📦 Empty -->
    <p v-else-if="filteredSeminars.length === 0" class="empty">
      No diploma topics match your search.
    </p>

    <!-- 🎓 Cards -->
    <div v-else class="grid">
      <SeminarCard
        v-for="s in filteredSeminars"
        :key="s.id"
        :seminar="s"
        mode="student"
      />
    </div>
  </div>
</template>

<style scoped>
.page {
  padding: 32px;
}

.search {
  padding: 10px 14px;
  width: 320px;
  margin-bottom: 24px;
  border-radius: 10px;
  border: 1px solid #ccc;
  font-size: 0.95rem;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
  gap: 24px;
}

.empty {
  margin-top: 40px;
  color: #666;
}
</style>
