<script setup>
    import Navbar from '../components/Navbar.vue';
    import Footer from '../components/Footer.vue';
    
    import { useForm } from '@inertiajs/vue3'

    const form = useForm({
        name: '',
        email: '',
        password: '',
        password_confirmation: '',
    })

    function register() {
        form.post('/register')
    }

</script>

<template>
    
    <Navbar />

    <div class="hero min-h-[calc(100vh-16rem)]">
        <div class="hero-content flex-col">
            <div class="card w-96 bg-base-100">
                <div class="card-body">
                    <h2 class="text-3xl font-bold text-center mb-6">Create Account</h2>

                    <form @submit.prevent="register">

                        <!-- Name -->
                        <label class="floating-label mb-6">
                            <input type="text"
                                   name="name"
                                   placeholder="John Doe"
                                   v-model="form.name"
                                   class="input input-bordered"
                                   :class="{ 'input-error' : form.errors.name }"
                                   >
                            <span>Name</span>
                        </label>
                        <div class="label">
                            <span v-if="form.errors.name" class="text-red-600">
                                {{ form.errors.name }}
                            </span>
                        </div>

                        <!-- Email -->
                        <label class="floating-label mb-6">
                            <input type="email"
                                   name="email"
                                   placeholder="mail@example.com"
                                   v-model="form.email"
                                   class="input input-bordered"
                                   :class="{ 'input-error' : form.errors.email }"
                                   >
                            <span>Email</span>
                        </label>
                        <div class="label">
                                <span v-if="form.errors.email" class="text-red-600">
                                    {{ form.errors.email }}
                                </span>
                            </div>

                        <!-- Password -->
                        <label class="floating-label mb-6">
                            <input type="password"
                                   name="password"
                                   placeholder="••••••••"
                                   class="input input-bordered"
                                   :class="{ 'input-error' : form.errors.password }"
                                   v-model="form.password"
                                   >
                            <span>Password</span>
                        </label>
                        <div class="label">
                            <span v-if="form.errors.password" class="text-red-600">
                                {{ form.errors.password }}
                            </span>
                        </div>

                        <!-- Password Confirmation -->
                        <label class="floating-label mb-6">
                            <input type="password"
                                    v-model="form.password_confirmation"
                                   name="password_confirmation"
                                   placeholder="••••••••"
                                   class="input input-bordered"
                                   :class="{ 'input-error' : form.errors.password_confirmation }"
                                   >
                            <span>Confirm Password</span>
                        </label>

                        <!-- Submit Button -->
                        <div class="form-control mt-8">
                            <button type="submit" class="btn btn-primary btn-sm w-full">
                                Register
                            </button>
                        </div>
                    </form>

                    <div class="divider">OR</div>
                    <p class="text-center text-sm">
                        Already have an account?
                        <a href="/login" class="link link-primary">Sign in</a>
                    </p>
                </div>
            </div>
        </div>
    </div>

    <Footer />
</template>