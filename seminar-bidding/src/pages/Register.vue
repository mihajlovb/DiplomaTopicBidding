<script setup>
import { ref } from "vue";
import { useRouter } from "vue-router";
import { auth, db } from "../firebase";
import {
  createUserWithEmailAndPassword,
  GoogleAuthProvider,
  signInWithPopup,
} from "firebase/auth";
import { doc, setDoc, getDoc, serverTimestamp } from "firebase/firestore";

const router = useRouter();

const firstName = ref("");
const lastName = ref("");
const email = ref("");
const password = ref("");
const role = ref("student");

const errorMessage = ref("");
const loading = ref(false);

// ========================
// EMAIL / PASSWORD REGISTER
// ========================
const register = async () => {
  errorMessage.value = "";

  if (!firstName.value || !lastName.value) {
    errorMessage.value = "First name and last name are required.";
    return;
  }

  if (password.value.length < 6) {
    errorMessage.value = "Password must be at least 6 characters.";
    return;
  }

  try {
    loading.value = true;

    const credentials = await createUserWithEmailAndPassword(
      auth,
      email.value,
      password.value
    );

    await setDoc(doc(db, "users", credentials.user.uid), {
      firstName: firstName.value,
      lastName: lastName.value,
      email: email.value,
      role: role.value,
      createdAt: serverTimestamp(),
    });

    router.push(role.value === "student" ? "/seminars" : "/professor");
  } catch (err) {
    errorMessage.value =
      err.code === "auth/email-already-in-use"
        ? "Email already in use."
        : err.message;
  } finally {
    loading.value = false;
  }
};

// ========================
// GOOGLE REGISTER
// ========================
const registerWithGoogle = async () => {
  errorMessage.value = "";

  try {
    loading.value = true;

    const provider = new GoogleAuthProvider();
    const result = await signInWithPopup(auth, provider);
    const user = result.user;

    const userRef = doc(db, "users", user.uid);
    const snap = await getDoc(userRef);

    // ➕ ако нема Firestore документ → креирај
    if (!snap.exists()) {
      const nameParts = user.displayName?.split(" ") || [];

      await setDoc(userRef, {
        firstName: nameParts[0] || "",
        lastName: nameParts.slice(1).join(" ") || "",
        email: user.email,
        role: role.value, // избраната улога
        createdAt: serverTimestamp(),
      });
    }

    router.push(role.value === "student" ? "/seminars" : "/professor");
  } catch (err) {
    errorMessage.value = err.message;
  } finally {
    loading.value = false;
  }
};
</script>

<<template>
  <div class="auth-wrapper">
    <div class="auth-card">
      <h2 class="auth-title">Register</h2>

      <input v-model="firstName" placeholder="First name" />
      <input v-model="lastName" placeholder="Last name" />
      <input v-model="email" type="email" placeholder="Email" />
      <input v-model="password" type="password" placeholder="Password" />

      <select v-model="role">
        <option value="student">Student</option>
        <option value="professor">Professor</option>
      </select>

      <button class="primary-btn" @click="register">
        Register
      </button>

      <button class="google-btn" @click="registerWithGoogle">
        Register with Google
      </button>

      <p v-if="errorMessage" class="error">
        {{ errorMessage }}
      </p>

      <p class="switch-auth">
        Already have an account?
        <router-link to="/login">Login</router-link>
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


