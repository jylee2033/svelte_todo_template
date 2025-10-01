<script lang="ts">
    import type { Todo } from "$lib/types";
    import Button from "./Button.svelte";
    import { fly } from "svelte/transition";

    interface Props {
        todo: Todo;
        onDelete: () => void;
        onChange: () => void;
    }

    let {todo = $bindable(), onDelete, onChange}: Props = $props();

    // TODO accept props
</script>

<!-- TODO apply a transition to todoItem: fly, fade, blur, scale, slide -->
<div class="todoItem" transition:fly={{duration: 300, x:-50}}>
    <!-- TODO make a checkbox -->
    <input type="checkbox" bind:checked={todo.done}/>

    <!-- TODO make a div for the todo title, toggle done class -->
     <div class:done={todo.done}>
        {todo.title}
     </div>

    <Button onclick={()=>{
        onDelete();
    }}>
        🗑
    </Button>

    <!-- TODO make a delete button here, here's a trash emoji btw: 🗑️ -->

</div>

<style>
    .todoItem {
        padding: 1rem;
        border: 2px solid var(--focus);
        background-color: var(--bg1);

        min-width: 400px;
        max-width: 400px;

        display: flex;
        flex-direction: row;
        align-items: center;
    }

    .done {
        text-decoration: line-through;
    }

    input[type="checkbox"] {
        scale: 1.5;
        margin: 0.5rem;
    }
</style>
