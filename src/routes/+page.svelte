<nav class="bg-gray-900 text-white px-8 py-4 flex gap-8 text-center justify-center items-center">
	<a href="/" class="hover:underline">Home</a>
	<a href="/about" class="hover:underline">About</a>
	<a href="/todo" class="hover:underline">Todo List</a>
	<a href="/contact" class="hover:underline">Contact</a>
	<a href="/account" class="hover:underline">Account</a>
</nav>
<main class="p-8">
	<h1 class="text-xl font-bold mb-8 text-center">Welcome to SvelteKit - Todo App!</h1>
	<p class="text-center">This is a simple todo list application built with SvelteKit.</p>
	<slot />
</main>