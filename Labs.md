# ToDos

- Add interface for Task
- Add component quick add
- Add service for task
- Add instruction how to test the error case

<p align="center">
 <img width="500" src="./assets/taskboard.png">
</p>

# Introduction

At this page, you find all task descriptions for the workshop.
Stay excited, have fun!

## Optional Tasks

**Please note** Tasks marke d with 🌟 are bonus tasks.
Feel free to solve them if you find some time.

## Slides

You can download the slides of this course [here](./assets/presentation/ngrx-power-workshop.pdf) 👨‍🏫 .

## Tasks

- [1. Introduce NgRx](#1-introduce-ngrx)
  - [Instrument @ngrx/schematics](#instrument--ngrx-schematics)
- [2. Add a NgRx Feature](#2-add-a-ngrx-feature)
- [3. Model State for Tasks](#3-model-state-for-tasks)
- [4. Create a Task](#4-create-a-task)
  - [Dispatch the Action](#dispatch-the-action)
    - [Hint](#hint)
  - [Use an Action Creator](#use-an-action-creator)
  - [Handle Action](#handle-action)
  - [Connect Reducer with the Store](#connect-reducer-with-the-store)
- [5. Display created Tasks](#5-display-created-tasks)
  - [Reducer - 🔬 Test what you have done](#reducer----test-what-you-have-done)
- [🌟 Allow Task to be in progress or to be done](#-allow-task-to-be-in-progress-or-to-be-done)
- [6. Save Task in Database](#6-save-task-in-database)
  - [Hint](#hint-1)
- [7. Load Task from Database](#7-load-task-from-database)
  - [Hint](#hint-2)
- [8. Effects - 🔬 Test what you have done](#8-effects----test-what-you-have-done)
- [🌟 Error Handling](#-error-handling)
  - [Hint](#hint-3)
- [🌟 Favor & Disfavor a Task](#-favor---disfavor-a-task)
  - [Hint](#hint-4)
- [9. Select tasks more efficiently](#9-select-tasks-more-efficiently)
- [10. Secure your store](#10-secure-your-store)
- [11. Display Task Details](#11-display-task-details)
  - [1st](#1st)
  - [2nd](#2nd)
  - [3rd](#3rd)
  - [4th](#4th)
  - [5th](#5th)
- [12. Refactor your Reducer](#12-refactor-your-reducer)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

# 1. Introduce NgRx

You should have an understanding of Redux now.
It is time to plug it into our Angular application.

## Instrument @ngrx/schematics

The team of _ngrx/platform_ did a great job providing some tooling that scaffolds the needed files for us.
Please run the following command to add the Store to your project.

```bash
ng g store State --root --module ./app.module --spec false
```

Have a look at the files that are created for you.
Your instructor will tell you which meaning each file has.

# 2. Add a NgRx Feature

NgRx can have a decentralized setup.
You can set up a `Feature` for each `@NgModule`.

Since we deal with tasks in this project we need to add an own module.
Create a _NgModule_ named **TaskBoardModule** and add a feature to it.

```bash
ng g feature taskboard/taskboard --module taskboard/taskboard.module --group --spec false
```

The following files should be created inside `taskboard/`.

```bash
taskboard/
|- actions/
   |- taskboard.actions.ts
|- effects/
   |- taskboard.effects.ts
|- reducers/
   |- taskboard.reducer.ts
|- ...
```

By creating a new feature you already enhance the application state.

![state-hierarchy](./assets/task-board-state-1.png)

**🎉 Congratulations** you are all set to start with the real implementation of your taskboard.

# 3. Model State for Tasks

The Store is the place where we need to manage our tasks.
We need to specify this part of the store using an _Interface_.

We call it `TasksSlice` because this is just a part of the whole store.
You will see that we will deal with a lot of _State_ interfaces.
It is cool to have an own suffix for the concrete state of tasks 😉.

```ts
/* taskboard.reducer.ts */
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

> **Think!** Why did we introduce a dictionary for tasks by specifying `[guid: string]: Task`?

# 4. Create a Task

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

- Create a Dumb Component (e.g. `taskboard/quick-add`)that provides a new Task instance.
  - `ng g c taskboard/quick-add --spec false`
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
/* taskboard.reducer.ts */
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

## Connect Reducer with the Store

This is the last step to wire everything up.
Your store need to know about your new reducer.
Therefore you have to register the reducer function and
the state slice you have defined.

- Place an `index.ts` next to the `taskboard.reducer.ts`
- Add the interfaces and configure the `ActionReducerMap`
- Export the `reducers` object and pass it to the ngrx feature being configured in `taskboard.module.ts`

```ts
// taskboard/reducers/index.ts

import { ActionReducerMap } from '@ngrx/store';
import * as fromRoot from '../../../reducers';
import * as fromTasks from './taskboard.reducer';

/* You will consolidate all future state slices in this interface */
export interface TaskboardState {
  tasks: fromTasks.Slice;
}

/* This interface is needed since "taskboard" is the name of the feature we have generated before */
export interface State extends fromRoot.State {
  taskboard: TaskboardState;
}

export const reducers: ActionReducerMap<TaskboardState> = {
  tasks: fromTasks.reducer
};
```

Notice that you now have added two additional interfaces.
It looks complicated but we really need them to be able to have a strongly
typed access to the store data.

Please find the current structure of your store in the image below.

![state-hierarchy](./assets/task-board-state-2.png)

```ts
// taskboard/taskboard.module.ts
import * as fromTaskboard from './reducers';
/* ... */

@NgModule({
  imports: [
    StoreModule.forFeature('taskboard', fromTaskboard.reducers)
    /* ... */
  ]
  /* ... */
})
export class TaskboardModule {}
```

> If you think _"Wow that was a tough task to do. 🤷‍"_ you are totally right.
> At the beginning it is hard but we get type safety in return minimizing runtime errors.
> An this is what makes our customers happy. 👍

# 5. Display created Tasks

Sick of starring at the Redux Developer Tools?
Than let's bind our entities to the view!

- Use the `Store` to select all created tasks.
- Generate a Component representing a single task.

```ts
import { Store, select } from '@ngrx/store';
/* ... */
this.tasks$ = this._store.pipe(select(state => /* select tasks */));
```

## Reducer - 🔬 Test what you have done

Time to take a deep breath and to relax while writing a test. 🏝

- Implement the following unit tests
- Place the test file next to the taskboard.reducer.
- The test file should have the name `taskboard.reducer.spec.ts`
- Execute the test with the commands `npm test` or `npm test -- --watch`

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

# 🌟 Allow Task to be in progress or to be done

# 6. Save Task in Database

It is time to connect our App with the Backend.
Therefore we introduce _Effects_ handling asynchronous operations.

![Redux Effect Flow](./assets/redux-effect-flow.png)

- Generate a service that executes a POST-Request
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

- The Angular Service can be added like so

  - `ng g service taskboard/lib/api-tasks`

  ```ts
  // api-tasks.service.ts

  /* ... */

  create(task: Task): Observable<Task> {
    return this._http.post('http://localhos:3000/tasks')
  }
  ```

- The Action `[Tasks] Create new Task` is now handled by the _Effect_
- You may want to rename this Action to _[Tasks/**API**] Create new Task_ to indicate that this action triggers an asynchronous operation.
- Introduce a new Action `[Tasks] Create new Task succeeded` that is handled by the reducer.
- In this sample we want to add a Task to the Store when the backend call succeeded.

# 7. Load Task from Database

- Add an Effect that is triggered when the Taskboard is displayed
- Load the Tasks from the Database using the Service `ApiTasksService`
- Write the loaded Tasks to the Store

## Hint

- Two Actions are needed to achieve this goal
  - `[Tasks/API] Load all Tasks`
  - `[Tasks/API] Load all Tasks succeeded`
- Use the LifeCycle Hook `ngOnInit` of `TaskboardComponent` to dispatch the action `[Tasks/API] Load all Tasks`

# 8. Effects - 🔬 Test what you have done

You can never know if an asynchronous operation succeeds or fails.
That's why it is important that you prepare your app for both scenarios.
A test is the perfect instrument to build a robust application.

Writing tests for an Effect comes with a complex setup.
You need to mock different streams.

But don't worry.
The library `rxjs-marbles` gets you covered.
It provides helpers to create streams based on a DSL (see [Documentation][rxjs-marble-testing]).
This API is a bit complex.
The following example will demonstrate you how everything works.

[rxjs-marble-testing]: https://github.com/ReactiveX/rxjs/blob/master/doc/marble-testing.md

- Add the following test creating a new task
- Study the code and clarify any questions
- **Add a test** for the effect that loads all tasks

```ts
import { TestBed } from '@angular/core/testing';
import { Actions } from '@ngrx/effects';
import { provideMockActions } from '@ngrx/effects/testing';
import { Observable, of } from 'rxjs';
import { ApiTasks } from '../../lib';
import { Task } from '../../models';
import {
  CreateTask,
  CreateTaskSucceeded,
  TaskboardActionTypes
} from '../actions/taskboard.actions';
import { TaskboardEffects } from './taskboard.effects';

import { marbles } from 'rxjs-marbles/jest';

describe('Taskboard Effects', () => {
  describe(`${TaskboardActionTypes.Create}`, () => {
    let effects: TaskboardEffects;
    let actions$: Observable<any>;
    let apiTasks: ApiTasks;

    beforeEach(() => {
      TestBed.configureTestingModule({
        providers: [
          TaskboardEffects,
          provideMockActions(() => actions$),
          {
            provide: ApiTasks,
            useFactory: () => ({ create: () => of() })
          }
        ]
      });

      effects = TestBed.get(TaskboardEffects);
      actions$ = TestBed.get(Actions);
      apiTasks = TestBed.get(ApiTasks);
    });

    describe('When action is raised', () => {
      it(
        'should add a task',
        marbles(m => {
          const task = { guid: '123' } as Task;
          const action = new CreateTask(task);
          const completion = new CreateTaskSucceeded(task);

          actions$ = m.hot('-a', { a: action });
          apiTasks.create = jest.fn(() => m.cold('---t', { t: task }));

          const expected = m.cold('----c', { c: completion });

          m.expect(effects.create).toBeObservable(expected);
        })
      );
    });
  });
});
```

# 🌟 Error Handling

Network requests can fail.
We need to inform the user that something unexpected
happened.

- Trigger an action if the the tasks could not be loaded successfully
- Store the error in the Store and show the error to the user.

## Hint

- The action could be named
  - `[Tasks/API] Error while loading all Tasks`

# 🌟 Favor & Disfavor a Task

Add further Effects that allow the user to favor or disfavor certain tasks.

## Hint

- Action Names
  - `[Tasks/API] Favor single Task`
  - `[Tasks/API] Favor single Task succeeded`
  - `[Tasks/API] Disfavor single Task`
  - `[Tasks/API] Disfavor single Task succeeded`

# 9. Select tasks more efficiently

- Instrument `createFeatureSelector` and `createSelector` to generate queries selecting data from your store.
- Create a selector providing an Array of Tasks.
- Use the selector inside your component

```ts
// taskboard/reducers/index.ts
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
this._store.pipe(select(state => state.tasks.entities));

// After
import { all } from './reducers/tasks.reducer';
this._store.pipe(select(all));
```

# 10. Secure your store

It is important that your Store is readonly.
Until now there is no guard that informs us if we accidentally mutate the state
(_Methods that potentially mutate state are: e.g.
Array.<sort|forEach|push|pop>, overriding properties directly_).

To ensure immutability we can use an extension for our store, that
deep freezes every object.
This leads into errors if you try to write directly to the store.

- Add the meta reducer `ngrx-store-freeze` to to your store.

```ts
// app/reducers/index.ts
import { storeFreeze } from 'ngrx-store-freeze';

// ...

export const metaReducers: MetaReducer<State>[] = !environment.production
  ? [storeFreeze]
  : [];
```

> ⏳ A deep freeze decreases runtime performance.
> That's `storeFreeze` is only activated in _Angular's Development Mode_.

> 🚨 Your store is secure now.
> If somehow the state gets mutated an error will be thrown in the
> `console`.

# 11. Display Task Details

- Add a page that allows to edit one task
- Add the `RouterState` to your Store
- **1st** Enhance the State definition
- **2nd** Create a selector providing route data (This replaces `Activated Route`)
- **3rd** Add the `StoreRouterConnectingModule` to your `AppModule`
- **4th** Create a selector to get the task by the current route parameter
- **5th** Use the created selector in `TaskDetailComponent`

> ℹ️ You will find the needed **RouteStateSerializer** here: [API-Docs][custom-router-state-serializer].

[custom-router-state-serializer]: https://github.com/ngrx/platform/blob/master/docs/router-store/api.md#custom-router-state-serializer

## 1st

```ts
// app/reducers/index.ts

import {
  ActionReducerMap,
  createFeatureSelector,
  createSelector
} from '@ngrx/store';
import { RouterStateUrl } from './router-state-url';

export interface State {
  router: fromRouter.RouterReducerState<RouterStateUrl>;
}

export const reducers: ActionReducerMap<State> = {
  router: fromRouter.routerReducer
};
```

## 2nd

```ts
// reducers/index.ts
const visitRouter = createFeatureSelector<
  fromRouter.RouterReducerState<RouterStateUrl>
>('router');

export const activatedRoute = createSelector(
  visitRouter,
  router => router.state
);
```

## 3rd

```ts
// app.module.ts

import {
  RouterStateSerializer,
  StoreRouterConnectingModule
} from '@ngrx/router-store';
import { StoreDevtoolsModule } from '@ngrx/store-devtools';

import { CustomSerializer } from './reducers/custom-serializer';
/* ... */

@NgModule({
  declarations: [AppComponent],
  imports: [
    /* ... */
    StoreModule.forRoot(reducers, { metaReducers }),
    StoreRouterConnectingModule
    /* ... */
  ],
  providers: [
    {
      provide: RouterStateSerializer,
      useClass: CustomSerializer
    }
  ],
  bootstrap: [AppComponent]
})
export class AppModule {}
```

## 4th

```ts
// taskboard/reducers/index.ts
import * as fromRoot from '../../reducers';

/* ... */

export const entities = createSelector(visitTaskboard, t => t.tasks.entities);

export const currentTask = createSelector(
  fromRoot.activatedRoute,
  entities,
  (route, tasks) => tasks[route.params.guid]
);
```

## 5th

```ts
// taskboard/containers/taskobard-details=taskboard-details.component.ts

/* ... */

@Component({
  /* ... */
})
export class TaskDetailsComponent {
  task$: Observable<Task>;

  constructor(private _store: Store<fromTaskboard.State>) {
    this.task$ = this._store.pipe(select(fromTaskboard.currentTask));
  }
  /* ... */
}
```

> **Very well done. 👏👏**
>
> Once again, this was a tough task.
> Please keep in mind that this was a one time setup.
> Now you have access to the route state information
> whenever and wherever you need them.

# 12. Refactor your Reducer

Honestly, we do not deal with many actions.
Nevertheless, the reducer function in `taskboard.reducer.ts` has a high complexity.
What if we could tidy this up a bit?
**Luckily**, we can!

The library **@ngrx/entity** provides useful typing and mutation helpers.

- Integrate @ngrx/entity
- Use the interface `EntityState<T>` to define your state slice.
- Use the entity adapter to...
  - create the initial state for the reducer
  - create a single tasks using `adapter.addOne`
  - set the task entities using `adapter.addAll`

```ts
// taskboard.reducer.ts
import { EntityState, createEntityAdapter } from '@ngrx/entity';

export interface Slice extends EntityState<Task> {}

export const adapter = createEntityAdapter<Task>({
  // tell the entity adapter what the primary key is
  selectId: task => task.guid
});

const initialState = adapter.getInitialState();

export function reducer(slice = initialState, action: TaskboardActions): Slice {
  switch (action.type) {
    case TaskboardActionTypes.CreateSucceeded:
    /* change code to use adapter.addOne(action.payload, slice) */

    case TaskboardActionTypes.LoadAllSucceeded:
    /* change code to use adapter.addAll(action.payload, slice) */

    default:
      return slice;
  }
}
```

# Credits

I want to thank my employer [co-IT.eu](https://co-IT.eu) allowing me
to build courses like this one. ❤️
It is a pleasure to empower Front-End Developers.

If you read this and if you can spend a minute of you time I am glad to receive any feedback or proposals from you to improve this course.

Rock On & Code
Gregor

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>
