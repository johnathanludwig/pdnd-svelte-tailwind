<script lang="ts">
	import { triggerPostMoveFlash } from '@atlaskit/pragmatic-drag-and-drop-flourish/trigger-post-move-flash';
	import { extractClosestEdge } from '@atlaskit/pragmatic-drag-and-drop-hitbox/closest-edge';
	import { reorderWithEdge } from '@atlaskit/pragmatic-drag-and-drop-hitbox/util/reorder-with-edge';
	import { monitorForElements } from '@atlaskit/pragmatic-drag-and-drop/element/adapter';
	import { onMount } from 'svelte';
	import Task from './task.svelte';
	import { getTasks, isTaskData, type TTask } from './task-data';

	let tasks = $state<TTask[]>(getTasks());

	onMount(() => {
		return monitorForElements({
			canMonitor({ source }) {
				return isTaskData(source.data);
			},
			onDrop({ location, source }) {
				const target = location.current.dropTargets[0];
				if (!target) {
					return;
				}

				const sourceData = source.data;
				const targetData = target.data;

				if (!isTaskData(sourceData) || !isTaskData(targetData)) {
					return;
				}

				const indexOfSource = tasks.findIndex((task) => task.id === sourceData.taskId);
				const indexOfTarget = tasks.findIndex((task) => task.id === targetData.taskId);

				if (indexOfTarget < 0 || indexOfSource < 0) {
					return;
				}

				const closestEdgeOfTarget = extractClosestEdge(targetData);

				tasks = reorderWithEdge({
					list: tasks,
					startIndex: indexOfSource,
					indexOfTarget,
					closestEdgeOfTarget,
					axis: 'vertical'
				});

				const element = document.querySelector(`[data-task-id="${sourceData.taskId}"]`);
				if (element instanceof HTMLElement) {
					triggerPostMoveFlash(element);
				}
			}
		});
	});
</script>

<div class="pt-6 my-0 mx-auto w-[420px]">
	<div class="flex flex-col gap-2 border border-solid rounded p-2">
		{#each tasks as task (task.id)}
			<Task {task} />
		{/each}
	</div>
</div>