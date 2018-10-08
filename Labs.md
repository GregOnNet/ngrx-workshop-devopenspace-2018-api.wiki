# Introduction

At this page, you find all task descriptions for the workshop.
Stay excited, have fun!

> **Please note** Tasks marked with `*` are bonus tasks.
> Feel free to solve them if you find some time.

# Introduce NgRx

You should have an understanding of Redux now.
It is time to plug it into our Angular application.

## Instrument @ngrx/schematics

The team of _ngrx/platform_ did a great job providing some tooling that scaffolds the needed files for us.
Please run the following command to add the Store to your project.

```bash
ng g store ...
```

Have a look at the files that are created for you.
Your instructor will tell you which meaning each file has.

# Add a NgRx Feature

NgRx can have a decentralized setup.
You can set up a `Feature` for each `@NgModule`.

Since we deal with tasks in this project we need to add an own module.
Create a _NgModule_ named **TasksModule** and add a feature to it.

```bash
ng generate module tasks
ng generate feature ... -m ./tasks/tasks.module
```

**🎉Congratulations** you are all set to start with the real implementation of your taskboard.

# Model State for Tasks

The Store is the place where we need to manage our tasks.
We need to specify this part of the store using an _Interface_.

We call it `TasksSlice` because this is just a part of the whole store.
You will see that we will deal with a lot of _*State_ interfaces.
It is cool to have an own suffix for the concrete state of tasks 😉.

```ts
export interface TasksSlice {
  [guid: string]: Task
}
```

You can introduce the following type for a _Task_.

```ts
export interface Task {
  guid:	string;
  title: string;
  text: string;
  isComplete: boolean;
  isInProgress: boolean;
  isFavorite: boolean;
}
```

Now you need to link your slice to the App state.
Refer to `/tasks/reducers/index.ts` and add the `TasksSLice` to the State interface.
Afterwards, add the reducer function to the `ActionsReducerMap<State>`

```
// index.ts
```

> **Think!** Why we introduced a dictionary for tasks by specifying `[guid: string]: Task`?

# Create a Task

The good news is that the hardest part is done!
Yes, I mean it.
Setting up the NgRx store can be a bit annoying.
You have to deal with a lot of files.
But trust me.
You will get used to it.
It is like training.
If you practise NgRx you will get quicker and quicker.

## Dispatch the Action

To store a task inside the store we need to dispatch an action transporting the needed information and the semantics that we wish to create a new task.

- Create a Dumb Component (e.g. `tasks/quick-add`)that provides a new Task instance.
- Let a Smart Component consume that task and dispatch an action having the type `[Tasks] Add new Task`

![Smart & Dumb Component Relation](./assets/smart-dumb-component-relation.png)

### Hint

The package [ts-guid](https://www.npmjs.com/package/ts-guid) helps you to generate a guid to make your task unique.

```ts
import { newGuid } from 'ts-guid';
const guid = newGuid();
```

`[Tasks] Add new Task`

## Use an Action Creator

## Handle Action

## Test what you have done

# Display created Tasks

# `*` Allow Task to be in progress or to be done

# Save Task in Database

# Load Task in Database

# Test what you have done

# `*` Favor & Unfavor a Task

# Edit a Task

# Refactor your Reducer