<p align="center">
 <img width="500" src="./assets/taskboard.png">
</p>

# Introductions

At this page, you find all task descriptions for the workshop.
Stay excited, have fun!

## Optional Tasks

**Please note** Tasks marked with `*` are bonus tasks.
Feel free to solve them if you find some time.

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

**🎉 Congratulations** you are all set to start with the real implementation of your taskboard.

# Model State for Tasks

The Store is the place where we need to manage our tasks.
We need to specify this part of the store using an _Interface_.

We call it `TasksSlice` because this is just a part of the whole store.
You will see that we will deal with a lot of _\*State_ interfaces.
It is cool to have an own suffix for the concrete state of tasks 😉.

```ts
/* tasks.reducer.ts */
export interface TasksSlice {
  entities: { [guid: string]: Task };
}

const initialValue: TasksSlice = {
  entities: {}
};
```

You can introduce the following type for a _Task_.

```ts
export interface Task {
  guid: string;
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

> **Think!** Why did we introduce a dictionary for tasks by specifying `[guid: string]: Task`?

# Create a Task

The good news is that the hardest part is done!
Yes, I mean it.
Setting up the NgRx store can be a bit annoying.
You have to deal with a lot of files.
But trust me.
You will get used to it.
It is like training.
If you practice NgRx you will get quicker and quicker.

## Dispatch the Action

To store a task inside the store we need to dispatch an action transporting the needed information and the semantics that we wish to create a new task.

- Create a Dumb Component (e.g. `tasks/quick-add`)that provides a new Task instance.
- Let a Smart Component consume that task and dispatch an action having the type `[Tasks] Create new Task`

![Smart & Dumb Component Relation](./assets/smart-dumb-component-relation.png)

```ts
/* Inside Smart Component */
constructor(private _store: Store<State>) {}

addTask(Task) {
  this._store.dispatch(/* { type, payload } */)
}
```

### Hint

The package [ts-guid](https://www.npmjs.com/package/ts-guid) helps you to generate a guid to make your task unique.

```ts
import { newGuid } from 'ts-guid';
const guid = newGuid();
```

> You may ask: _"How should I know that an action was dispatched?"_
> There is an extension for both [Firefox][redux-ff]
> and [Chrome][redux-gc] that show you all
> dispatched actions and even more. Check it out!

[redux-ff]: https://addons.mozilla.org/en-US/firefox/addon/remotedev/
[redux-gc]: https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd

## Use an Action Creator

Good, you have dispatched your first actions.
We can do a little bit better at this point.

Dispatching an action inline is not reusable.
That's why we introduce an _Action Creator_.

- Add the Action CreateTask having a type and a payload of type _Task_.

```ts
/* tasks.actions.ts */
export enum TasksActionTypes {
  Create: '[Tasks] Create new Task'
}

export class CreateTask {
  readonly type = TasksActions.Create;

  constructor(public payload: Task) {}
}

export type TasksActionUnion = CreateTask;
```

## Handle Action

There is one final step to make a real change to your state.

- Implement the reducer function and add the dispatched task to the state.

```ts
/* tasks.reducer.ts */
export function reducer(slice = initialValue, action: TasksActionUnion) {
  switch (action.type) {
    case TasksActionTypes.Create:
      return {
        ...slice,
        entities: {
          ...slice.entities,
          [action.payload.guid]: action.payload
        }
      };
  }
}
```

# Display created Tasks

Sick of starring at the Redux Developer Tools?
Than let's bind our entities to the view!

- Use the `Store` to select all created Tasks

```ts
import { Store, select } from '@ngrx/store';
/* ... */
this.tasks$ = this._store.pipe(select(state => /* select tasks *//));
```

## Test what you have done

Time to take a deep breath and to relax while writing a test. 🏝

```ts
// tasks.reducer.spec.ts

describe(`${TasksActionTypes.Create}`, () => {
  describe(`When the action is raised`, () => {
    it('should a new task to the state', () => {});
  });

  describe('When no guid is passed', () => {
    it('should add no task', => {});
  });
});
```

# `*` Allow Task to be in progress or to be done

# Save Task in Database

It is time to connect our App with the Backend.
Therefore we introduce _Effects_ handling asynchronous operations.

![Redux Effect Flow](./assets/redux-effect-flow.png)

- Add a new Effect creating a Task
- Add _EffectsModule_ to your Module
- Reference the the Effect-Class using `EffectsModule.foreFeature()`

```ts
// tasks.effects.ts

/* ... */
@Effect loadAll = this.actions$.pipe(
  ofType(EffectsActionTypes.Create),
  switchMap(action => this._yourTasksService.loadAll()),
  map(tasks => new CreateSuccess(tasks))
)
```

## Hint

- The Action `[Tasks] Create new Task` is now handled by the _Effect_
- You may want to rename this Action to _[Tasks/**API**] Create new Task_ to indicate that this action triggers an asynchronous operation.
- Introduce a new Action `[Tasks] Create new Task succeeded` that is handled by the reducer.
- In this sample we want to add a Task to the Store when the backend call succeeded.

# Load Task from Database

- Add an Effect that is triggered when the Taskboard is displayed
- Load the Tasks from the Database using a Service
- Write the loaded Tasks to the Store

## Hint

- Two Actions are needed to achieve this goal
  - `[Tasks/API] Load all Tasks`
  - `[Tasks/API] Load all Tasks succeeded`

# Select tasks more efficiently

- Instrument `createFeatureSelector` and `createSelector` to generate queries selecting data from your store.
- Create a selector providing an Array of Tasks.
- Use the selector inside your component

```ts
// tasks/reducers/index.ts
import { createFeatureSelector, createSelector } from '@ngrx/store'; 


// ...

const visitTaskBoard: State<> = createFeatureSelector('taskboard');
const all = createSelector(visitTaskboard, slice =>
  Object.values(slice.entities)
);
```

```ts
// In you component

// Before
this._store.pipe(select(state => state.tasks.entities))

// After
import { all } from './reducers/tasks.reducer';
this._store.pipe(select(all))
```

# `*` Error Handling

Network requests can fail.
We need to inform the user that something unexpected
happened.

- Trigger an action if the the tasks could not be loaded successfully
- Store the error in the Store and show the error to the user.

## Hint

- The action could be named
  - `[Tasks/API] Error while loading all Tasks`

# Test what you have done

# `*` Favor & Disfavor a Task

Add further Effects that allow the user to favor or disfavor certain tasks.

## Hint

- Action Names
  - `[Tasks/API] Favor single Task`
  - `[Tasks/API] Favor single Task succeeded`
  - `[Tasks/API] Disfavor single Task`
  - `[Tasks/API] Disfavor single Task succeeded`

# Edit a Task

- Add a page that allows to edit one task
  - Use the `RouterStoreModule` instead of `Activated route`

## Hint

- You find the RouteStateSerializer here: []()

# Refactor your Reducer



# Credits

I want to thank my employer [co-IT.eu](https://co-IT.eu) allowing me
to build courses like this one. ❤️
It is a pleasure to empower Front-End Developers.

If you read this and if you can spend a minute of you time I am glad to receive any feedback or proposals from you to improve this course.

Rock On & Code
Gregor
