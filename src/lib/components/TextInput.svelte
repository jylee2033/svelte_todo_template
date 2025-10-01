<script lang="ts">
  import { BlockReason } from 'firebase/ai';

    interface Props {
        value?: string;
        placeholder?: string;
        label?: string;
        style?: string;
    }

    let { value = $bindable(), placeholder, label, style } : Props = $props();

    // TODO
    // 1. accept the above props
    // 2. make value bindable
</script>

<div id="inputHolder" {style}>
    {#if label}
        <label> {label} </label>
    {/if}
    <input bind:value={value} type="text" {placeholder}/>

    <!-- TODO make a label here -->
    <!-- TODO make a text input, remember to bind the value -->
</div>

<style>
    input {
        border: var(--focus) 2px solid;
        border-radius: 5px;
        background-color: var(--fg0);
        padding: 0.5rem;
        margin: 0.25rem;

        outline: 0;

        flex:1;
    }

    #inputHolder {
        display: flex;
        align-items: center;
        gap: 0.5rem;
    }
</style>
