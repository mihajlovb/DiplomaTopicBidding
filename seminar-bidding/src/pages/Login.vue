<script setup>
import { ref } from "vue";
import { auth, db } from "../firebase";
import {
  signInWithEmailAndPassword,
  GoogleAuthProvider,
  signInWithPopup,
} from "firebase/auth";
import { doc, getDoc } from "firebase/firestore";
import { useRouter } from "vue-router";

const router = useRouter();

/* ====== STATE ====== */
const email = ref("");
const password = ref("");
const errorMessage = ref("");

/* ====== EMAIL / PASSWORD LOGIN ====== */
const login = async () => {
  errorMessage.value = "";

  if (!email.value || !password.value) {
    errorMessage.value = "Email and password are required";
    return;
  }

  try {
    const credentials = await signInWithEmailAndPassword(
      auth,
      email.value,
      password.value
    );

    const snap = await getDoc(
      doc(db, "users", credentials.user.uid)
    );

    if (!snap.exists()) {
      // theoretically should not happen, but safe fallback
      return router.push("/register");
    }

    const role = snap.data().role;
    router.push(role === "student" ? "/seminars" : "/professor");
  } catch (error) {
    errorMessage.value = "Invalid email or password";
  }
};

/* ====== GOOGLE LOGIN ====== */
const loginWithGoogle = async () => {
  errorMessage.value = "";

  try {
    const provider = new GoogleAuthProvider();
    const result = await signInWithPopup(auth, provider);
    const uid = result.user.uid;

    const snap = await getDoc(doc(db, "users", uid));

    if (!snap.exists()) {
      // Google user without role yet
      return router.push("/register");
    }

    const role = snap.data().role;
    router.push(role === "student" ? "/seminars" : "/professor");
  } catch (error) {
    errorMessage.value = error.message;
  }
};
</script>

<template>
  <div class="auth-wrapper">
    <div class="auth-card">
      <h2 class="auth-title">Login</h2>

      <input v-model="email" type="email" placeholder="Email" />
      <input v-model="password" type="password" placeholder="Password" />

      <button class="primary-btn" @click="login">
        Login
      </button>

      <button class="google-btn" @click="loginWithGoogle">
        Login with Google
      </button>

      <p v-if="errorMessage" class="error">
        {{ errorMessage }}
      </p>

      <p class="switch-auth">
        Don’t have an account?
        <router-link to="/register">Register</router-link>
      </p>
    </div>
  </div>
</template>


<style scoped>
.auth-wrapper {
  min-height: 100vh;
  width: 100vw;
  background: #66b2b2;

  display: flex;
  align-items: center;
  justify-content: center;
}

.auth-card {
  background: white;
  width: 100%;
  max-width: 420px;
  padding: 32px;
  border-radius: 14px;
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.15);
}

.auth-title {
  text-align: center;
  margin-bottom: 24px;
}

.auth-card input,
.auth-card select {
  width: 100%;
  padding: 12px;
  margin-bottom: 14px;
  border-radius: 8px;
  border: 1px solid #ccc;
}

.primary-btn,
.google-btn {
  width: 100%;
  padding: 12px;
  border-radius: 8px;
  font-weight: 600;
  border: none;
}

.primary-btn {
  background: #2563eb;
  color: white;
}

.google-btn {
  background: #4285f4;
  color: white;
  margin-top: 10px;
}

.switch-auth {
  margin-top: 16px;
  text-align: center;
}

</style>
