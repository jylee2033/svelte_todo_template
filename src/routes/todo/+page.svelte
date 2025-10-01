<script lang="ts">
    import Button from "$lib/components/Button.svelte";
    import TextInput from "$lib/components/TextInput.svelte";
    import TodoItem from "$lib/components/TodoItem.svelte";
    // import { onTodoChange, setTodoItem } from "$lib/firebase";
    import type { Todo } from "$lib/types";

    // Some placeholder items, we can delete these once networking is done.
    let todoList: { [id: string]: Todo } = $state({
        "1": {
            id: "1",
            title: "Prep workshop note",
            done: true,
        },
        "2": {
            id: "2",
            title: "Prep workshop demo",
            done: false,
        },
        "3": {
            id: "3",
            title: "Sleep",
            done: false,
        },
    });

    // TODO decalre state for title and filter
    let todoTitle = $state("default");
    let filterText = $state("");

    let filteredTodoItems = $derived.by(()=>{
        if (filterText.length < 3){
            return todoList;
        }

        const newList : { [id: string]: Todo } = {};

        for(const todo of Object.values(todoList)){
            if (todo.title.includes(filterText)) {
                newList[todo.id] = todo;
            }
        }
        return newList;
    })

    // TODO use $derived.by to filter

    function addTodoItem() {
        // TODO add the current todo item, use crypto.uuid for a unique id.
        const newId = crypto.randomUUID();
        const todoItem : Todo = {
            id: newId,
            title: todoTitle,
            done: false
        };
        todoList[newId] = todoItem;
        todoTitle = "";
    }

    function deleteTodoItem(id: string) {
        // TODO delete a item using this id
        delete todoList[id];
    }

    function updateTodoItem(todo: Todo) {
        // TODO update a todo item, needed for db integration.
    }

    // TODO, when doing db integration, use $effect here to subscribe to db changes.
</script>

<h1>My TODO List</h1>

<div style="display: flex; flex-direction:column; width:400px;">

    <!-- TODO, make a TextInput for filtering -->

    <p>
        TEST: {todoTitle}
    </p>

    <div class="hori">
        <!-- TODO make a textinput for todo title -->
        <TextInput bind:value={filterText} label={"Todo Title"} placeholder="your title here..."/>
        <Button onclick={()=>{
            addTodoItem();
        }}>
            Submit
        </Button>
        <!-- TODO make a button a add a new todoItem -->
    </div>
</div>

<div class="todoList">
    {#each Object.values(filteredTodoItems) as todo}
        <TodoItem todo={todo} 
            onChange={()=>{}} 
            onDelete={()=>{
                deleteTodoItem(todo.id);
        }}></TodoItem>
    {/each}
    <!-- TODO write a #each loop here to display each todo item -->

    <!-- TODO in loop, display TodoItem component, and bind the todo item to the object. -->
</div>

<!-- Import and put the TodoList Component here, and give it the list of todoItems. -->

<style>
    .hori {
        display: flex;
        gap: 0.5rem;
    }
    .todoList {
        display: flex;
        flex-direction: column-reverse;
        gap: 0.5rem;
    }
</style>
