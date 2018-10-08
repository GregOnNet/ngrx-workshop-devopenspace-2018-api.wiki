# Labs

At this page, you find all task descriptions for the workshop.
Stay excited, have fun!

> **Please note** Tasks marked with `*` are bonus tasks.
> Feel free to solve them if you find some time.

## Introduce NgRx

You should have an understanding of Redux now.
It is time to plug it into our Angular application.

### Instrument @ngrx/schematics

The team of _ngrx/platform_ did a great job providing some tooling that scaffolds the needed files for us.
Please run the following command to add the Store to your project.

```bash
ng g store ...
```

Have a look at the files that are created for you.
Your instructor will tell you which meaning each file has.

## Add a NgRx Feature

NgRx can have a decentralized setup.
You can set up a `Feature` for each `@NgModule`.

Since we deal with tasks in this project we need to add an own module.
Create a _NgModule_ named **TasksModule** and add a feature to it.

```bash
ng generate module tasks
ng generate feature ... -m ./tasks/tasks.module
```

**🎉Congratulations** you are all set to start with the real implementation of your taskboard.

## Model State for Tasks

The Store is the place where we need to manage our tasks.
We need to specify these

```ts
export interface TasksSlice {
  [guid: string]: Task
}

export interface Task {
  guid:	string;
  title: string;
  text: string;
  isComplete: boolean;
  isInProgress: boolean;
  isFavorite: boolean;
}
```

> **Think!** Why we introduced a dictionary for tasks by specifying `[guid: string]: Task`?

## Create a Task

### Create an Action 

- [ts-guid](https://www.npmjs.com/package/ts-guid)

```ts
import { newGuid } from 'ts-guid';
const guid = newGuid();
```

`[Tasks] Add new Task`

### Dispatch the Action

### Handle Action

### Test what you have done

## Display created Tasks

## `*` Allow Task to be in progress or to be done

## Save Task in Database

## Load Task in Database

## Test what you have done

## `*` Favor & Unfavor a Task

## Edit a Task

## Refactor your Reducer