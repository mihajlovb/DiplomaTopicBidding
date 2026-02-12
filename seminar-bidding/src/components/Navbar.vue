<script setup>
import { ref, onMounted } from "vue";
import { useRouter } from "vue-router";
import { auth, db } from "../firebase";
import { doc, getDoc } from "firebase/firestore";

const router = useRouter();

const role = ref(null);
const loading = ref(true);

const logout = async () => {
  await auth.signOut();
  router.push("/login");
};

onMounted(async () => {
  if (!auth.currentUser) return;

  const userSnap = await getDoc(
    doc(db, "users", auth.currentUser.uid)
  );

  if (userSnap.exists()) {
    role.value = userSnap.data().role; // "student" | "professor"
  }

  loading.value = false;
});
</script>

<template>
  <nav class="navbar" v-if="!loading">
    <div class="left">
      <!-- PROFESSOR NAV -->
      <template v-if="role === 'professor'">
        <button @click="$router.push('/professor')">
          Diploma Topics
        </button>

        <button
          class="create"
          @click="$router.push('/professor/create')"
        >
          + Create
        </button>
      </template>

      <!-- STUDENT NAV -->
      <template v-else-if="role === 'student'">
        <button @click="$router.push('/seminars')">
          Available Topics
        </button>

        <button @click="$router.push('/my-applications')">
          My Applications
        </button>
      </template>
    </div>

    <button class="logout" @click="logout">
      Logout
    </button>
  </nav>
</template>


<style scoped>
.navbar {
  background: #0f766e;
  color: white;
  display: flex;
  justify-content: space-between;
  padding: 14px 24px;
  align-items: center;
}

.left {
  display: flex;
  gap: 12px;
}

button {
  background: transparent;
  border: 1px solid white;
  color: white;
  padding: 8px 14px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 500;
}

button:hover {
  background: rgba(255,255,255,0.15);
}

button.create {
  background: #22c55e;
  border-color: #22c55e;
}

button.create:hover {
  background: #16a34a;
}

.logout {
  border-color: white;
}
</style>
