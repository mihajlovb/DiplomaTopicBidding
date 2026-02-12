<script setup>
import { useRouter } from "vue-router";

const props = defineProps({
  seminar: Object,
  mode: {
    type: String,
    default: "professor",
  },
});

const router = useRouter();

const viewApplications = () => {
  router.push(`/seminars/${props.seminar.id}/applications`);
};

const viewDetails = () => {
  router.push(`/seminars/${props.seminar.id}`);
};
</script>

<template>
  <div class="seminar-card">
    <!-- HEADER -->
    <div class="header">
      <h3>{{ seminar.title }}</h3>

      <span class="status-badge" :class="seminar.status">
        {{ seminar.status }}
      </span>
    </div>

    <!-- DESCRIPTION -->
    <p class="description">
      {{ seminar.description }}
    </p>

    <!-- META -->
    <div class="meta">
      <span v-if="seminar.mentorName">
        👨‍🏫 {{ seminar.mentorName }}
      </span>

      <span v-if="seminar.applicantCount !== undefined">
        👨‍🎓 {{ seminar.applicantCount }} applicants
      </span>

      <span v-if="seminar.assignedStudentId" class="assigned">
        ✔ Assigned
      </span>
    </div>

    <!-- ACTIONS -->
    <div class="actions">
      <!-- STUDENT -->
      <button
        v-if="mode === 'student'"
        class="primary"
        @click="viewDetails"
      >
        More Details
      </button>

      <!-- PROFESSOR -->
      <button
        v-if="mode === 'professor' && seminar.status === 'open'"
        class="primary"
        @click="viewApplications"
      >
        View Applications
      </button>
    </div>
  </div>
</template>
<style scoped>
.seminar-card {
  background: white;
  border-radius: 16px;
  padding: 20px;
  box-shadow: 0 10px 25px rgba(0,0,0,0.1);
  display: flex;
  flex-direction: column;
  gap: 14px;
  transition: all 0.25s ease;
}

.seminar-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 18px 40px rgba(0,0,0,0.18);
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.description {
  color: #555;
  font-size: 0.95rem;
}

.meta {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  font-size: 0.85rem;
  color: #444;
}

.assigned {
  color: #0f766e;
  font-weight: 600;
}

.status-badge {
  padding: 6px 12px;
  border-radius: 999px;
  font-size: 0.75rem;
  font-weight: 600;
}

.status-badge.open {
  background: #dcfce7;
  color: #166534;
}

.status-badge.assigned {
  background: #fee2e2;
  color: #991b1b;
}

.actions {
  margin-top: auto;
}

button {
  width: 100%;
  padding: 10px;
  border-radius: 10px;
  border: none;
  cursor: pointer;
  font-weight: 600;
  background: #2563eb;
  color: white;
}
</style>
