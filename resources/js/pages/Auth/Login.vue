<script setup>

    import Navbar from '../components/Navbar.vue';
    import Footer from '../components/Footer.vue';

    import { useForm } from '@inertiajs/vue3';

    const form = useForm({
        email: '',
        password: '',
        remember: false,
    })

    function login () {
        form.post('/login')
    }

</script>

<template>
    <Navbar />
        <div class="hero min-h-[calc(100vh-16rem)]">
            <div class="hero-content flex-col">
                <div class="card w-96 bg-base-100">
                    <div class="card-body">
                        <h2 class="text-3xl font-bold text-center mb-6">Welcome Back</h2>

                         <form @submit.prevent="login">
                            <label class="floating-label mb-6">
                                <input type="email"
                                    name="email"
                                    placeholder="mail@example.com"
                                    v-model="form.email"
                                    class="input input-bordered"
                                    :class="{ 'input-error' : form.errors.email }"
                                    required
                                    autofocus>
                                <span>Email</span>
                            </label>
                            <div class="label">
                                <span v-if="form.errors.email" class="text-red-600">
                                    {{ form.errors.email }}
                                </span>
                            </div>

                            <label class="floating-label mb-6">
                                <input type="password"
                                    v-model="form.password"
                                    name="password"
                                    placeholder="••••••••"
                                    class="input input-bordered"
                                    :class="{ 'input-error' : form.errors.password }"
                                    required>
                                <span>Password</span>
                            </label>

                            <div class="label">
                                <span v-if="form.errors.password" class="text-red-600">
                                    {{ form.errors.password }}
                                </span>
                            </div>

                            <div class="form-control mt-4">
                                <label class="label cursor-pointer justify-start">
                                    <input type="checkbox"
                                        name="remember"
                                        class="checkbox"
                                        v-model="form.remember"
                                    >
                                    <span class="label-text ml-2">Remember me</span>
                                </label>
                            </div>

                        <!-- Submit Button -->
                            <div class="form-control mt-8">
                                <button type="submit" class="btn btn-primary btn-sm w-full">
                                    Sign In
                                </button>
                            </div>
                        </form>
                        <div class="divider">OR</div>
                            <p class="text-center text-sm">
                                Don't have an account?
                            <a href="/register" class="link link-primary">Register</a>
                        </p>
                    </div>
                </div>
            </div>
        </div>
    <Footer />
</template>