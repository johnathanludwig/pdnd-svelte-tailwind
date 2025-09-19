<script lang="ts">
	import type { Edge } from '@atlaskit/pragmatic-drag-and-drop-hitbox/types';

	type Orientation = 'horizontal' | 'vertical';

	const edgeToOrientationMap: Record<Edge, Orientation> = {
		top: 'horizontal',
		bottom: 'horizontal',
		left: 'vertical',
		right: 'vertical'
	};

	const orientationStyles: Record<Orientation, string> = {
		horizontal:
			'h-(--line-thickness) left-(--terminal-radius) right-0 before:left-(--negative-terminal-size)',
		vertical:
			'w-(--line-thickness) top-(--terminal-radius) bottom-0 before:top-(--negative-terminal-size)'
	};

	const edgeStyles: Record<Edge, string> = {
		top: 'top-(--line-offset) before:top-(--offset-terminal)',
		right: 'right-(--line-offset) before:right-(--offset-terminal)',
		bottom: 'bottom-(--line-offset) before:bottom-(--offset-terminal)',
		left: 'left-(--line-offset) before:left-(--offset-terminal)'
	};

	const strokeSize = 2;
	const terminalSize = 8;
	const offsetToAlignTerminalWithLine = (strokeSize - terminalSize) / 2;

	let { edge, gap }: { edge: Edge; gap: string } = $props();

	const orientation = $derived(edgeToOrientationMap[edge]);
	const orientationStyle = $derived(orientationStyles[orientation]);
	const edgeStyle = $derived(edgeStyles[edge]);
</script>

<div
	style:--line-thickness="{strokeSize}px"
	style:--line-offset="calc(-0.5 * (${gap} + {strokeSize}px))"
	style:--terminal-size="{terminalSize}px"
	style:--terminal-radius="{terminalSize / 2}px"
	style:--negative-terminal-size="-{terminalSize}px"
	style:--offset-terminal="{offsetToAlignTerminalWithLine}px"
	class="pointer-events-none absolute z-10 box-border bg-blue-700 before:absolute before:h-(--terminal-size) before:w-(--terminal-size) before:rounded-full before:border-[length:var(--line-thickness)] before:border-solid before:border-blue-700 before:content-[''] {orientationStyle} {edgeStyle}"
></div>
