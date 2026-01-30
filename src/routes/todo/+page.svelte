<script lang="ts">
	type Todo = {
		id: number;
		text: string;
		done: boolean;
	};

	let todos: Todo[] = [];
	let newTodo = '';
	let counter = 1;

	function addTodo() {
		if (!newTodo.trim()) return;

		todos = [
			...todos,
			{ id: counter++, text: newTodo, done: false }
		];
		newTodo = '';
	}

	function toggleTodo(id: number) {
		todos = todos.map(todo =>
			todo.id === id ? { ...todo, done: !todo.done } : todo
		);
	}
</script>

<a href="/" class="inline-block text-center mt-6 text-blue-600 ml-10 ">Back to Home</a>
<div class="max-w-md bg-white p-6 rounded-lg shadow justify-center mx-auto mt-10">
	<h1 class="text-2xl font-bold mb-4">Todos</h1>

	<div class="flex gap-2 mb-4">
		<input
			class="flex-1 border px-3 py-2 rounded"
			placeholder="New todo"
			bind:value={newTodo}
			on:keydown={(e) => e.key === 'Enter' && addTodo()}
		/>
		<button
			class="bg-blue-600 text-white px-4 rounded"
			on:click={addTodo}
		>
			Add
		</button>
	</div>

	<ul class="space-y-2">
		{#each todos as todo}
			<li class="flex items-center justify-between">
				<a
					href={`/todo/${todo.id}`}
					class="flex-1"
				>
					<span
						class="cursor-pointer"
						class:line-through={todo.done}
						class:text-gray-400={todo.done}
					>
						{todo.text}
					</span>
				</a>

				<input
					type="checkbox"
					checked={todo.done}
					on:change={() => toggleTodo(todo.id)}
				/>
			</li>
		{/each}
	</ul>
</div>