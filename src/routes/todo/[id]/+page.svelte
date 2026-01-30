<script lang="ts">
	export let data: { id: number };
</script>

<div class="max-w-md bg-white p-6 rounded-lg shadow justify-center mx-auto mt-10">
	<h1 class="text-2xl font-bold mb-2">
		Todo Details
	</h1>

	<p class="text-gray-600">
		Todo ID: <span class="font-semibold">{data.id}</span>
	</p>

	<a
		href="/todo"
		class="inline-block mt-4 text-blue-600 underline"
	>
		← Back to list
	</a>
</div>