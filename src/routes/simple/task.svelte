<script lang="ts">
	import {
		attachClosestEdge,
		extractClosestEdge,
		type Edge
	} from '@atlaskit/pragmatic-drag-and-drop-hitbox/closest-edge';
	import {
		draggable,
		dropTargetForElements
	} from '@atlaskit/pragmatic-drag-and-drop/element/adapter';
	import { pointerOutsideOfPreview } from '@atlaskit/pragmatic-drag-and-drop/element/pointer-outside-of-preview';
	import { setCustomNativeDragPreview } from '@atlaskit/pragmatic-drag-and-drop/element/set-custom-native-drag-preview';
	import { GripVertical } from 'lucide-svelte';
	import DropIndicator from './drop-indicator.svelte';
	import Status from './status.svelte';
	import { getTaskData, isTaskData, type TTask } from './task-data';

	interface TaskState {
		type: 'idle' | 'preview' | 'is-dragging' | 'is-dragging-over';
		container?: HTMLElement;
		closestEdge?: Edge | null;
	}

	let { task }: { task: TTask } = $props();

	const stateStyles: Partial<Record<TaskState['type'], string>> = {
		'is-dragging': 'opacity-40'
	};

	const idle: TaskState = { type: 'idle' };
	let taskState = $state<TaskState>(idle);
	let previewContainer = $state<HTMLElement | undefined>();
</script>

<div class="relative">
	<div
		data-task-id={task.id}
		class={[
			'flex flex-row items-center rounded border border-solid bg-white p-2 pl-0 text-sm hover:cursor-grab hover:bg-slate-100',
			stateStyles[taskState.type]
		]}
		{@attach (node) =>
			draggable({
				element: node,
				getInitialData() {
					return getTaskData(task);
				},
				// onGenerateDragPreview({ nativeSetDragImage }) {
				// 	setCustomNativeDragPreview({
				// 		nativeSetDragImage,
				// 		getOffset: pointerOutsideOfPreview({
				// 			x: '16px',
				// 			y: '8px'
				// 		}),
				// 		render({ container }) {
				// 			taskState = { type: 'preview', container };
				// 			previewContainer = container;
				// 		}
				// 	});
				// },
				onDragStart() {
					taskState = { type: 'is-dragging' };
				},
				onDrop() {
					taskState = idle;
				}
			})}
		{@attach (node) =>
			dropTargetForElements({
				element: node,
				canDrop({ source }) {
					if (source.element === node) {
						return false;
					}
					return isTaskData(source.data);
				},
				getData({ input }) {
					const data = getTaskData(task);
					return attachClosestEdge(data, {
						element: node,
						input,
						allowedEdges: ['top', 'bottom']
					});
				},
				getIsSticky() {
					return true;
				},
				onDragEnter({ self }) {
					const closestEdge = extractClosestEdge(self.data);
					taskState = { type: 'is-dragging-over', closestEdge };
				},
				onDrag({ self }) {
					const closestEdge = extractClosestEdge(self.data);

					if (taskState.type === 'is-dragging-over' && taskState.closestEdge === closestEdge) {
						return;
					}
					taskState = { type: 'is-dragging-over', closestEdge };
				},
				onDragLeave() {
					taskState = idle;
				},
				onDrop() {
					taskState = idle;
				}
			})}
	>
		<div class="flex w-6 justify-center">
			<GripVertical size={10} />
		</div>
		<span class="flex-shrink flex-grow truncate">{task.content}</span>
		<Status status={task.status} />
	</div>
	{#if taskState.type === 'is-dragging-over' && taskState.closestEdge}
		<DropIndicator edge={taskState.closestEdge} gap="8px" />
	{/if}
</div>

<!-- TODO how to portal? -->
{#if taskState.type === 'preview' && previewContainer}
	{@html `<div id="drag-preview-portal"></div>`}
	{#snippet dragPreview()}
		<div class="rounded border-solid bg-white p-2">{task.content}</div>
	{/snippet}
	{@const portal = previewContainer.appendChild(
		(() => {
			const div = document.createElement('div');
			div.innerHTML = `<div class="border-solid rounded p-2 bg-white">${task.content}</div>`;
			return div;
		})()
	)}
{/if}
