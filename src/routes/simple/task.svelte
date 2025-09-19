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
	import { onMount } from 'svelte';
	import invariant from 'tiny-invariant';
	import DropIndicator from './drop-indicator.svelte';
	import Status from './status.svelte';
	import { getTaskData, isTaskData, type TTask } from './task-data';

	interface TaskState {
		type: 'idle' | 'preview' | 'is-dragging' | 'is-dragging-over';
		container?: HTMLElement;
		closestEdge?: Edge | null;
	}

	const stateStyles: Partial<Record<TaskState['type'], string>> = {
		'is-dragging': 'opacity-40'
	};

	const idle: TaskState = { type: 'idle' };

	let { task }: { task: TTask } = $props();

	let ref: HTMLDivElement;
	let state = $state<TaskState>(idle);
	let previewContainer = $state<HTMLElement | undefined>();

	onMount(() => {
		invariant(ref);

		const cleanup = [
			draggable({
				element: ref,
				getInitialData() {
					return getTaskData(task);
				},
				onGenerateDragPreview({ nativeSetDragImage }) {
					setCustomNativeDragPreview({
						nativeSetDragImage,
						getOffset: pointerOutsideOfPreview({
							x: '16px',
							y: '8px'
						}),
						render({ container }) {
							state = { type: 'preview', container };
							previewContainer = container;
						}
					});
				},
				onDragStart() {
					state = { type: 'is-dragging' };
				},
				onDrop() {
					state = idle;
				}
			}),

			dropTargetForElements({
				element: ref,
				canDrop({ source }) {
					if (source.element === ref) {
						return false;
					}
					return isTaskData(source.data);
				},
				getData({ input }) {
					const data = getTaskData(task);
					return attachClosestEdge(data, {
						element: ref,
						input,
						allowedEdges: ['top', 'bottom']
					});
				},
				getIsSticky() {
					return true;
				},
				onDragEnter({ self }) {
					const closestEdge = extractClosestEdge(self.data);
					state = { type: 'is-dragging-over', closestEdge };
				},
				onDrag({ self }) {
					const closestEdge = extractClosestEdge(self.data);

					if (state.type === 'is-dragging-over' && state.closestEdge === closestEdge) {
						return;
					}
					state = { type: 'is-dragging-over', closestEdge };
				},
				onDragLeave() {
					state = idle;
				},
				onDrop() {
					state = idle;
				}
			})
		];

		return () => {
			cleanup.forEach((fn) => fn());
		};
	});
</script>

<div class="relative">
	<div
		bind:this={ref}
		data-task-id={task.id}
		class="flex text-sm bg-white flex-row items-center border border-solid rounded p-2 pl-0 hover:bg-slate-100 hover:cursor-grab {stateStyles[
			state.type
		] ?? ''}"
	>
		<div class="w-6 flex justify-center">
			<GripVertical size={10} />
		</div>
		<span class="truncate flex-grow flex-shrink">{task.content}</span>
		<Status status={task.status} />
	</div>
	{#if state.type === 'is-dragging-over' && state.closestEdge}
		<DropIndicator edge={state.closestEdge} gap="8px" />
	{/if}
</div>

{#if state.type === 'preview' && previewContainer}
	{@html `<div id="drag-preview-portal"></div>`}
	{#snippet dragPreview()}
		<div class="border-solid rounded p-2 bg-white">{task.content}</div>
	{/snippet}
	{@const portal = previewContainer.appendChild(
		(() => {
			const div = document.createElement('div');
			div.innerHTML = `<div class="border-solid rounded p-2 bg-white">${task.content}</div>`;
			return div;
		})()
	)}
{/if}