<script setup>

    import { computed } from 'vue';
    import { usePage, Link } from '@inertiajs/vue3'

    const page = usePage()

    const user = computed(() => page.props.auth.user)

</script>

<template>
    <nav class="navbar bg-base-100">
        <div class="navbar-start">
            <a href="/" class="btn btn-ghost text-xl">🐦 Chirper</a>
        </div>
        <div class="navbar-end gap-2">
            <div v-if="user">
                <span class="text-sm">{{ user.name }}</span>
                <Link
                    href="/logout"
                    method="post"
                    as="button"
                    class="btn btn-ghost btn-sm"
                >
                Log out
                </Link>
            </div>
            <div v-else>
                <a href="/login" class="btn btn-ghost btn-sm">Sign In</a>
                <a href="/register" class="btn btn-primary btn-sm">Sign Up</a>
            </div>
        </div>
    </nav>
</template>