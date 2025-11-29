<script lang="ts">
    import { onMount, onDestroy } from 'svelte';
    import { writable } from 'svelte/store';

    export let showKeys = true;
    export let position: 'bottom-right' | 'bottom-left' = 'bottom-right';

    const pressed = writable(new Map<string, string>());

    const keyAlias: Record<string, string> = {
        ' ': 'Space',
        'ArrowUp': '↑',
        'ArrowDown': '↓',
        'ArrowLeft': '←',
        'ArrowRight': '→',
        'Control': 'Ctrl',
        'Alt': 'Alt',
        'Shift': 'Shift',
        'Meta': 'Cmd',
        'Escape': 'Esc',
    };

    function niceKey(k: string) {
        return keyAlias[k] ?? (k.length === 1 ? k.toUpperCase() : k);
    }

    function onKeyDown(e: KeyboardEvent) {
        pressed.update(m => {
            const newMap = new Map(m);
            newMap.set(e.code, niceKey(e.key));
            return newMap;
        });
    }

    function onKeyUp(e: KeyboardEvent) {
        pressed.update(m => {
            const newMap = new Map(m);
            newMap.delete(e.code);
            return newMap;
        });
    }

    onMount(() => {
        window.addEventListener('keydown', onKeyDown);
        window.addEventListener('keyup', onKeyUp);
        return () => {
            window.removeEventListener('keydown', onKeyDown);
            window.removeEventListener('keyup', onKeyUp);
        }
    });
</script>

<div>
    <div class="ui-container">
        <h1>3D Scene Viewer</h1>
        <p>Use mouse to navigate the 3D scene.</p>
    </div>

    <div class="key-display {position}" aria-hidden="false" style="display: {showKeys ? 'block' : 'none'}">
        {#if $pressed.size > 0}
            <div class="keys">
                {#each Array.from($pressed.values()) as label}
                    <span class="key">{label}</span>
                {/each}
            </div>
        {:else}
            <div class="no-keys">No keys pressed</div>
        {/if}
    </div>

    <style>
        .ui-container {
            position: absolute;
            margin:0;
            left: 20px;
            color: white;
            z-index: 10;
            font-family: Arial, sans-serif;
        }

        .key-display {
            position: fixed;
            bottom: 18px;
            z-index: 9999;
            font-family: Arial, sans-serif;
            pointer-events: none;
            user-select: none;
        }

        .key-display.bottom-right { right: 18px; }
        .key-display.bottom-left { left: 18px; }

        .keys, .no-keys {
            display: flex;
            gap: 6px;
            align-items: center;
            background: rgba(0,0,0,0.5);
            padding: 6px 8px;
            border-radius: 8px;
            color: white;
            font-size: 13px;
            box-shadow: 0 1px 6px rgba(0,0,0,0.6);
        }

        .key {
            background: rgba(255,255,255,0.06);
            border: 1px solid rgba(255,255,255,0.08);
            padding: 4px 8px;
            border-radius: 6px;
            font-weight: 600;
            color: #fff;
            font-size: 12px;
            min-width: 26px;
            text-align: center;
        }
    </style>
</div>