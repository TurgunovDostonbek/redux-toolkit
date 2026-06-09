# Redux Toolkit — To'liq Qo'llanma (O'zbek tilida)

> Ushbu qo'llanma Redux Toolkit ni noldan to professional darajagacha tushuntiradi.

---

## MUNDARIJA

1. [Redux nima?](#1-redux-nima)
2. [Redux Toolkit nima va nega kerak?](#2-redux-toolkit-nima-va-nega-kerak)
3. [Asosiy tushunchalar](#3-asosiy-tushunchalar)
4. [O'rnatish](#4-ornatish)
5. [Store — dasturimizning xotirasi](#5-store--dasturimizning-xotirasi)
6. [Slice — qismlarni boshqarish](#6-slice--qismlarni-boshqarish)
7. [Actions — buyruqlar](#7-actions--buyruqlar)
8. [Reducers — o'zgartiruvchilar](#8-reducers--ozgartiruvchilar)
9. [useSelector — ma'lumotni o'qish](#9-useselector--malumotni-oqish)
10. [useDispatch — action yuborish](#10-usedispatch--action-yuborish)
11. [Amaliy misol: Counter (Hisoblagich)](#11-amaliy-misol-counter-hisoblagich)
12. [Amaliy misol: Todo List](#12-amaliy-misol-todo-list)
13. [Async Thunk — server bilan ishlash](#13-async-thunk--server-bilan-ishlash)
14. [Amaliy misol: API dan ma'lumot olish](#14-amaliy-misol-api-dan-malumot-olish)
15. [RTK Query — zamonaviy data fetching](#15-rtk-query--zamonaviy-data-fetching)
16. [Xatolardan saqlanish](#16-xatolardan-saqlanish)
17. [Loyiha strukturasi](#17-loyiha-strukturasi)
18. [Qisqacha takrorlash](#18-qisqacha-takrorlash)

---

## 1. Redux nima?

### Oddiy tushuntirish

Tasavvur qiling: siz katta restoran egasisiz. Har bir stol o'zining buyurtmasini to'g'ridan-to'g'ri oshpazga aytsa — tartibsizlik bo'ladi. Shuning uchun **markaziy buyurtma daftari** bor — hamma buyurtmalar shu yerga yoziladi, oshpaz shu daftardan qaraydi.

**Redux** ham shunday — bu React ilovangizning **markaziy xotirasi** (State Management).

### Muammo nima?

React-da har bir komponent o'zining `state`-iga ega:

```jsx
// BU MUAMMO YARATADI
function Header() {
  // Header bu ma'lumotni bilmaydi
}

function Sidebar() {
  const [user, setUser] = useState(null); // faqat Sidebar biladi
}

function Footer() {
  // Footer ham bilmaydi
}
```

Agar `Header`, `Sidebar`, va `Footer` — hammasi bir xil foydalanuvchi ma'lumotini ko'rsatishi kerak bo'lsa, `props drilling` (ma'lumotni yuqoridan pastga uzatish) chalkash bo'ladi.

### Redux yechimi

```
┌─────────────────────────────────────┐
│           REDUX STORE               │
│  { user: {...}, cart: [...], ... }  │
└──────────────┬──────────────────────┘
               │
    ┌──────────┼──────────┐
    │          │          │
 Header    Sidebar    Footer
 (o'qiydi) (o'qiydi) (o'qiydi)
```

**Barcha komponentlar bir markazdan o'qiydi!**

---

## 2. Redux Toolkit nima va nega kerak?

### Eski Redux (murakkab)

```js
// Eski usulda action type lar
const INCREMENT = 'counter/increment';
const DECREMENT = 'counter/decrement';

// Eski usulda action creator
function increment() {
  return { type: INCREMENT };
}

// Eski usulda reducer — ko'p kod!
function counterReducer(state = { value: 0 }, action) {
  switch (action.type) {
    case INCREMENT:
      return { value: state.value + 1 };
    case DECREMENT:
      return { value: state.value - 1 };
    default:
      return state;
  }
}

// Store sozlash — qo'shimcha paketlar kerak
import { createStore, applyMiddleware } from 'redux';
import thunk from 'redux-thunk';
const store = createStore(counterReducer, applyMiddleware(thunk));
```

Bu juda ko'p qo'shimcha kod!

### Redux Toolkit (oson)

```js
import { createSlice, configureStore } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment: (state) => { state.value += 1; },
    decrement: (state) => { state.value -= 1; },
  },
});

const store = configureStore({
  reducer: { counter: counterSlice.reducer },
});
```

**Redux Toolkit (RTK)** — rasmiy, tavsiya etilgan usul. Kamroq kod, ko'p imkoniyat.

### RTK nimani hal qiladi?

| Muammo | RTK yechimi |
|--------|-------------|
| Ko'p boilerplate (takrorlanuvchi kod) | `createSlice` — hammasi bir joyda |
| Async action lar murakkab | `createAsyncThunk` — tayyor yechim |
| Immutability (o'zgartirmaslik qoidasi) | Immer kutubxonasi ichida o'rnatilgan |
| Store sozlash qiyin | `configureStore` — avtomatik sozlaydi |
| DevTools ulash | Avtomatik ulangan |

---

## 3. Asosiy tushunchalar

Redux 3 ta asosiy tushunchaga asoslanadi:

### 3.1 State (Holat)

Bu — ilovangizning **hozirgi ma'lumotlari**. Masalan:

```js
{
  user: { name: "Ali", isLoggedIn: true },
  cart: [{ id: 1, name: "Kitob", price: 25000 }],
  counter: { value: 5 }
}
```

### 3.2 Action (Buyruq)

Bu — "nima sodir bo'ldi?" degan **xabar**. Oddiy JavaScript obyekti:

```js
{ type: "counter/increment" }
{ type: "cart/addItem", payload: { id: 1, name: "Kitob" } }
{ type: "user/login", payload: { name: "Ali", email: "ali@mail.com" } }
```

- `type` — majburiy, nima bo'lganini aytadi
- `payload` — ixtiyoriy, qo'shimcha ma'lumot

### 3.3 Reducer (O'zgartiruvchi)

Bu — action ga asoslanib **state ni yangilaydigan funksiya**:

```js
// Eski state + action → Yangi state
function reducer(state, action) {
  // ...
  return newState;
}
```

### Jarayon qanday ishlaydi?

```
Foydalanuvchi tugma bosadi
        ↓
   Action yaratiladi
   { type: "counter/increment" }
        ↓
   dispatch() ga yuboriladi
        ↓
   Reducer ishga tushadi
   (eski state + action → yangi state)
        ↓
   Store yangilanadi
        ↓
   Komponentlar qayta render bo'ladi
```

---

## 4. O'rnatish

### Yangi loyiha uchun

```bash
# Vite bilan React loyiha yaratish
npm create vite@latest my-app -- --template react
cd my-app
npm install

# Redux Toolkit va React-Redux o'rnatish
npm install @reduxjs/toolkit react-redux
```

### Mavjud loyihaga qo'shish

```bash
npm install @reduxjs/toolkit react-redux
```

### Paketlar nima qiladi?

- **`@reduxjs/toolkit`** — Redux Toolkit o'zi (createSlice, configureStore, createAsyncThunk)
- **`react-redux`** — Redux ni React bilan bog'laydigan ko'prik (useSelector, useDispatch, Provider)

---

## 5. Store — dasturimizning xotirasi

### Store nima?

Store — bu **markaziy xotira**. Barcha state shu yerda saqlanadi.

### Store yaratish

```js
// src/store/store.js

import { configureStore } from '@reduxjs/toolkit';

const store = configureStore({
  reducer: {
    // Bu yerga slice reducer larni qo'shamiz
    // counter: counterReducer,
    // user: userReducer,
  },
});

export default store;
```

### `configureStore` nima qiladi?

1. Store yaratadi
2. Redux DevTools ni avtomatik ulaydi
3. `redux-thunk` middleware ni avtomatik qo'shadi
4. Development rejimida xatolarni tekshiradi

### Store ni ilovaga ulash

`main.jsx` (yoki `index.js`) faylida:

```jsx
// src/main.jsx

import React from 'react';
import ReactDOM from 'react-dom/client';
import { Provider } from 'react-redux';  // ← import
import store from './store/store';         // ← store import
import App from './App';

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <Provider store={store}>   {/* ← store ni o'rab oladi */}
      <App />
    </Provider>
  </React.StrictMode>
);
```

**`Provider`** — bu barcha komponentlarga store ga kirish huquqi beradi.

---

## 6. Slice — qismlarni boshqarish

### Slice nima?

**Slice** — bu Redux state ning bir **bo'lagi** (qismi). Masalan:
- `counterSlice` — hisoblagich uchun
- `userSlice` — foydalanuvchi uchun
- `cartSlice` — savat uchun

Har bir slice o'zining:
- `initialState` — boshlang'ich holati
- `reducers` — o'zgartiruvchi funksiyalari
- `actions` — avtomatik yaratilgan buyruqlar

ni o'z ichiga oladi.

### Slice yaratish

```js
// src/features/counter/counterSlice.js

import { createSlice } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',         // ← slice nomi (action type prefix bo'ladi)
  initialState: {          // ← boshlang'ich state
    value: 0,
    step: 1,
  },
  reducers: {              // ← bu yerda reducers yozamiz
    increment: (state) => {
      state.value += state.step;  // ← to'g'ridan-to'g'ri o'zgartiramiz!
    },
    decrement: (state) => {
      state.value -= state.step;
    },
    reset: (state) => {
      state.value = 0;
    },
    setStep: (state, action) => {
      state.step = action.payload;  // ← payload dan qiymat olamiz
    },
    incrementByAmount: (state, action) => {
      state.value += action.payload;
    },
  },
});

// Action creator larni eksport qilamiz
export const {
  increment,
  decrement,
  reset,
  setStep,
  incrementByAmount,
} = counterSlice.actions;

// Reducer ni eksport qilamiz
export default counterSlice.reducer;
```

### MUHIM: Nima uchun `state.value += 1` ishlaydi?

Oddiy JavaScript da bu xato bo'lardi — state ni to'g'ridan-to'g'ri o'zgartirish mumkin emas. Lekin RTK ichida **Immer** kutubxonasi bor. U sizning "mutatsiya" ko'ringan kodingizni aslida yangi state qaytaruvchi kod ga aylantiradi.

```js
// Siz yozganingiz:
state.value += 1;

// Immer aslida qiladigan ish:
return { ...state, value: state.value + 1 };
```

---

## 7. Actions — buyruqlar

### Action nima?

```js
// Action — oddiy obyekt
{ type: "counter/increment" }
{ type: "counter/incrementByAmount", payload: 5 }
```

- `type` — qaysi slice / qaysi reducer ishlashi kerakligini bildiradi
- `payload` — qo'shimcha ma'lumot

### Action Creator nima?

`createSlice` avtomatik ravishda **action creator** — action yaratuvchi funksiyalar — hosil qiladi:

```js
// createSlice bu funksiyalarni avtomatik yaratadi:
counterSlice.actions.increment()
// qaytaradi: { type: "counter/increment" }

counterSlice.actions.incrementByAmount(5)
// qaytaradi: { type: "counter/incrementByAmount", payload: 5 }
```

Shuning uchun biz shunday eksport qilamiz:

```js
export const { increment, decrement, incrementByAmount } = counterSlice.actions;
```

Keyin komponentda:

```js
import { increment } from './counterSlice';

dispatch(increment());           // → { type: "counter/increment" }
dispatch(incrementByAmount(5));  // → { type: "counter/incrementByAmount", payload: 5 }
```

---

## 8. Reducers — o'zgartiruvchilar

### Reducer qoidalari

1. **Sof funksiya** (Pure function) bo'lishi kerak — bir xil input → bir xil output
2. **Side effect** bo'lmasligi kerak — API chaqirish, console.log muhim emas lekin haqiqiy ish qilmasin
3. **State ni bevosita o'zgartirmasligi kerak** — lekin RTK da Immer tufayli bu avtomatik

### Reducer da `action.payload` ishlatish

```js
reducers: {
  // Payload yo'q
  increment: (state) => {
    state.value += 1;
  },

  // Payload bor — raqam
  incrementByAmount: (state, action) => {
    state.value += action.payload;  // action.payload = 5
  },

  // Payload bor — obyekt
  addUser: (state, action) => {
    // action.payload = { name: "Ali", age: 25 }
    state.users.push(action.payload);
  },

  // Payload bor — id bo'yicha o'chirish
  removeUser: (state, action) => {
    // action.payload = "user-id-123"
    state.users = state.users.filter(user => user.id !== action.payload);
  },
}
```

### `prepare` callback — payload ni formatlash

Ba'zan dispatch qilishdan oldin payload ni o'zgartirmoqchi bo'lasiz:

```js
import { createSlice, nanoid } from '@reduxjs/toolkit';

const todosSlice = createSlice({
  name: 'todos',
  initialState: [],
  reducers: {
    addTodo: {
      reducer: (state, action) => {
        state.push(action.payload);
      },
      prepare: (text) => ({
        payload: {
          id: nanoid(),      // avtomatik unique id
          text,
          completed: false,
          createdAt: new Date().toISOString(),
        },
      }),
    },
  },
});

// Ishlatish:
dispatch(addTodo("Kitob o'qish"));
// payload: { id: "abc123", text: "Kitob o'qish", completed: false, createdAt: "..." }
```

---

## 9. useSelector — ma'lumotni o'qish

### `useSelector` nima?

Bu hook — Redux store dagi **ma'lumotni o'qish** uchun ishlatiladi.

```js
import { useSelector } from 'react-redux';

function Counter() {
  // Store dan counter.value ni olamiz
  const count = useSelector((state) => state.counter.value);

  return <div>{count}</div>;
}
```

### `useSelector` qanday ishlaydi?

```js
useSelector((state) => state.counter.value)
//                ↑
//         Bu yerda state = butun store
//         { counter: { value: 5, step: 1 }, user: {...}, ... }
```

Siz store ning qaysi qismini kerak ekanligini ko'rsatasiz.

### Bir nechta qiymat olish

```js
function UserProfile() {
  // Variant 1 — alohida-alohida
  const name = useSelector((state) => state.user.name);
  const email = useSelector((state) => state.user.email);
  const isLoggedIn = useSelector((state) => state.user.isLoggedIn);

  // Variant 2 — obyekt sifatida (ehtiyot bo'ling — har safar qayta render)
  const user = useSelector((state) => state.user);

  return (
    <div>
      <p>{name}</p>
      <p>{email}</p>
    </div>
  );
}
```

### Selector funksiyalarini alohida yozish (tavsiya etiladi)

```js
// counterSlice.js da
export const selectCount = (state) => state.counter.value;
export const selectStep = (state) => state.counter.step;

// Komponentda
import { selectCount, selectStep } from './counterSlice';

function Counter() {
  const count = useSelector(selectCount);
  const step = useSelector(selectStep);
  // ...
}
```

Bu yondashuv kodni qayta ishlatishga (reusability) imkon beradi.

---

## 10. useDispatch — action yuborish

### `useDispatch` nima?

Bu hook — store ga **action yuborish** uchun ishlatiladi.

```js
import { useDispatch } from 'react-redux';
import { increment, decrement } from './counterSlice';

function Counter() {
  const dispatch = useDispatch();

  return (
    <div>
      <button onClick={() => dispatch(increment())}>+</button>
      <button onClick={() => dispatch(decrement())}>-</button>
    </div>
  );
}
```

### Payload bilan dispatch

```js
function Counter() {
  const dispatch = useDispatch();

  const handleAdd = () => {
    dispatch(incrementByAmount(10));  // payload = 10
  };

  return <button onClick={handleAdd}>+10 qo'sh</button>;
}
```

### Event dan payload olish

```js
function StepInput() {
  const dispatch = useDispatch();

  const handleChange = (e) => {
    dispatch(setStep(Number(e.target.value)));
  };

  return <input type="number" onChange={handleChange} />;
}
```

---

## 11. Amaliy misol: Counter (Hisoblagich)

Keling, hamma narsani birlashtirib amaliy misol ko'raylik.

### Fayl strukturasi

```
src/
├── store/
│   └── store.js
├── features/
│   └── counter/
│       ├── counterSlice.js
│       └── Counter.jsx
├── App.jsx
└── main.jsx
```

### 1-qadam: Slice yaratish

```js
// src/features/counter/counterSlice.js

import { createSlice } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',
  initialState: {
    value: 0,
    step: 1,
  },
  reducers: {
    increment: (state) => {
      state.value += state.step;
    },
    decrement: (state) => {
      state.value -= state.step;
    },
    reset: (state) => {
      state.value = 0;
    },
    setStep: (state, action) => {
      state.step = action.payload;
    },
  },
});

export const { increment, decrement, reset, setStep } = counterSlice.actions;

export const selectCount = (state) => state.counter.value;
export const selectStep = (state) => state.counter.step;

export default counterSlice.reducer;
```

### 2-qadam: Store yaratish

```js
// src/store/store.js

import { configureStore } from '@reduxjs/toolkit';
import counterReducer from '../features/counter/counterSlice';

const store = configureStore({
  reducer: {
    counter: counterReducer,
  },
});

export default store;
```

### 3-qadam: Provider bilan o'rash

```jsx
// src/main.jsx

import React from 'react';
import ReactDOM from 'react-dom/client';
import { Provider } from 'react-redux';
import store from './store/store';
import App from './App';
import './index.css';

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <Provider store={store}>
      <App />
    </Provider>
  </React.StrictMode>
);
```

### 4-qadam: Counter komponenti

```jsx
// src/features/counter/Counter.jsx

import React from 'react';
import { useSelector, useDispatch } from 'react-redux';
import {
  increment,
  decrement,
  reset,
  setStep,
  selectCount,
  selectStep,
} from './counterSlice';

function Counter() {
  const count = useSelector(selectCount);
  const step = useSelector(selectStep);
  const dispatch = useDispatch();

  return (
    <div style={{ textAlign: 'center', padding: '20px' }}>
      <h1>Hisoblagich: {count}</h1>

      <div>
        <button onClick={() => dispatch(decrement())}>-</button>
        <span style={{ margin: '0 20px', fontSize: '24px' }}>{count}</span>
        <button onClick={() => dispatch(increment())}>+</button>
      </div>

      <div style={{ marginTop: '10px' }}>
        <label>Qadam: </label>
        <input
          type="number"
          value={step}
          min={1}
          onChange={(e) => dispatch(setStep(Number(e.target.value)))}
        />
      </div>

      <button onClick={() => dispatch(reset())} style={{ marginTop: '10px' }}>
        Nolga qaytarish
      </button>
    </div>
  );
}

export default Counter;
```

### 5-qadam: App da ishlatish

```jsx
// src/App.jsx

import Counter from './features/counter/Counter';

function App() {
  return (
    <div>
      <h1>Redux Toolkit Misol</h1>
      <Counter />
    </div>
  );
}

export default App;
```

---

## 12. Amaliy misol: Todo List

### Fayl strukturasi

```
src/
├── store/store.js
├── features/
│   └── todos/
│       ├── todosSlice.js
│       └── TodoList.jsx
└── App.jsx
```

### todosSlice.js

```js
// src/features/todos/todosSlice.js

import { createSlice, nanoid } from '@reduxjs/toolkit';

const todosSlice = createSlice({
  name: 'todos',
  initialState: {
    items: [],
    filter: 'all',  // 'all' | 'active' | 'completed'
  },
  reducers: {
    addTodo: {
      reducer: (state, action) => {
        state.items.push(action.payload);
      },
      prepare: (text) => ({
        payload: {
          id: nanoid(),
          text,
          completed: false,
        },
      }),
    },

    toggleTodo: (state, action) => {
      const todo = state.items.find((item) => item.id === action.payload);
      if (todo) {
        todo.completed = !todo.completed;
      }
    },

    deleteTodo: (state, action) => {
      state.items = state.items.filter((item) => item.id !== action.payload);
    },

    editTodo: (state, action) => {
      // action.payload = { id, text }
      const todo = state.items.find((item) => item.id === action.payload.id);
      if (todo) {
        todo.text = action.payload.text;
      }
    },

    setFilter: (state, action) => {
      state.filter = action.payload;
    },

    clearCompleted: (state) => {
      state.items = state.items.filter((item) => !item.completed);
    },
  },
});

export const {
  addTodo,
  toggleTodo,
  deleteTodo,
  editTodo,
  setFilter,
  clearCompleted,
} = todosSlice.actions;

// Selector lar
export const selectAllTodos = (state) => state.todos.items;
export const selectFilter = (state) => state.todos.filter;

// Computed selector — filtrlangan todo lar
export const selectFilteredTodos = (state) => {
  const todos = state.todos.items;
  const filter = state.todos.filter;

  if (filter === 'active') return todos.filter((t) => !t.completed);
  if (filter === 'completed') return todos.filter((t) => t.completed);
  return todos;
};

export default todosSlice.reducer;
```

### TodoList.jsx

```jsx
// src/features/todos/TodoList.jsx

import React, { useState } from 'react';
import { useSelector, useDispatch } from 'react-redux';
import {
  addTodo,
  toggleTodo,
  deleteTodo,
  setFilter,
  clearCompleted,
  selectFilteredTodos,
  selectFilter,
} from './todosSlice';

function TodoList() {
  const [inputText, setInputText] = useState('');
  const dispatch = useDispatch();
  const todos = useSelector(selectFilteredTodos);
  const currentFilter = useSelector(selectFilter);

  const handleAdd = () => {
    if (inputText.trim()) {
      dispatch(addTodo(inputText));
      setInputText('');
    }
  };

  const handleKeyDown = (e) => {
    if (e.key === 'Enter') handleAdd();
  };

  return (
    <div>
      <h2>Todo List</h2>

      {/* Yangi todo qo'shish */}
      <div>
        <input
          value={inputText}
          onChange={(e) => setInputText(e.target.value)}
          onKeyDown={handleKeyDown}
          placeholder="Yangi vazifa..."
        />
        <button onClick={handleAdd}>Qo'shish</button>
      </div>

      {/* Filter tugmalar */}
      <div>
        {['all', 'active', 'completed'].map((f) => (
          <button
            key={f}
            onClick={() => dispatch(setFilter(f))}
            style={{ fontWeight: currentFilter === f ? 'bold' : 'normal' }}
          >
            {f === 'all' ? 'Hammasi' : f === 'active' ? 'Bajarilmagan' : 'Bajarilgan'}
          </button>
        ))}
      </div>

      {/* Todo lar ro'yxati */}
      <ul>
        {todos.map((todo) => (
          <li key={todo.id}>
            <input
              type="checkbox"
              checked={todo.completed}
              onChange={() => dispatch(toggleTodo(todo.id))}
            />
            <span style={{ textDecoration: todo.completed ? 'line-through' : 'none' }}>
              {todo.text}
            </span>
            <button onClick={() => dispatch(deleteTodo(todo.id))}>O'chirish</button>
          </li>
        ))}
      </ul>

      <button onClick={() => dispatch(clearCompleted())}>
        Bajarilganlarni tozalash
      </button>
    </div>
  );
}

export default TodoList;
```

---

## 13. Async Thunk — server bilan ishlash

### Muammo

Redux reducer lar **sinxron** (sof funksiya). Lekin API chaqirish **asinkron**. Nima qilamiz?

### `createAsyncThunk` yechimi

```js
import { createAsyncThunk } from '@reduxjs/toolkit';

// 1-argument: action type nomi
// 2-argument: async funksiya (payload creator)
const fetchUsers = createAsyncThunk(
  'users/fetchAll',
  async () => {
    const response = await fetch('https://jsonplaceholder.typicode.com/users');
    return response.json();  // bu qaytargan narsa payload bo'ladi
  }
);
```

### Thunk uchun Lifecycle action lar

`createAsyncThunk` avtomatik ravishda **3 ta action** yaratadi:

```
fetchUsers.pending    → so'rov boshlandi
fetchUsers.fulfilled  → so'rov muvaffaqiyatli tugadi
fetchUsers.rejected   → so'rovda xato bo'ldi
```

### `extraReducers` bilan ishlash

```js
const usersSlice = createSlice({
  name: 'users',
  initialState: {
    list: [],
    status: 'idle',    // 'idle' | 'loading' | 'succeeded' | 'failed'
    error: null,
  },
  reducers: {
    // oddiy sync reducers bu yerda
  },
  extraReducers: (builder) => {
    builder
      // So'rov boshlanganda
      .addCase(fetchUsers.pending, (state) => {
        state.status = 'loading';
        state.error = null;
      })
      // So'rov muvaffaqiyatli bo'lganda
      .addCase(fetchUsers.fulfilled, (state, action) => {
        state.status = 'succeeded';
        state.list = action.payload;  // API dan kelgan ma'lumot
      })
      // Xato bo'lganda
      .addCase(fetchUsers.rejected, (state, action) => {
        state.status = 'failed';
        state.error = action.error.message;
      });
  },
});
```

### Xato ushlash

```js
const fetchUser = createAsyncThunk(
  'users/fetchById',
  async (userId, { rejectWithValue }) => {
    try {
      const response = await fetch(`/api/users/${userId}`);
      if (!response.ok) {
        throw new Error('Foydalanuvchi topilmadi');
      }
      return response.json();
    } catch (error) {
      return rejectWithValue(error.message);  // rejected ga custom xato yuborish
    }
  }
);

// rejected handler:
.addCase(fetchUser.rejected, (state, action) => {
  state.error = action.payload;  // rejectWithValue dan kelgan qiymat
})
```

### Thunk ichida boshqa action larni dispatch qilish

```js
const loginUser = createAsyncThunk(
  'user/login',
  async (credentials, { dispatch, getState }) => {
    const response = await api.login(credentials);

    // Boshqa action dispatch qilish
    dispatch(fetchUserProfile(response.userId));

    // Joriy state o'qish
    const currentState = getState();

    return response;
  }
);
```

---

## 14. Amaliy misol: API dan ma'lumot olish

### Fayl strukturasi

```
src/
├── store/store.js
├── features/
│   └── users/
│       ├── usersSlice.js
│       └── UsersList.jsx
```

### usersSlice.js

```js
// src/features/users/usersSlice.js

import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';

// Async thunk — API dan foydalanuvchilarni olish
export const fetchUsers = createAsyncThunk(
  'users/fetchAll',
  async (_, { rejectWithValue }) => {
    try {
      const response = await fetch('https://jsonplaceholder.typicode.com/users');
      if (!response.ok) throw new Error('So\'rovda xato');
      return response.json();
    } catch (error) {
      return rejectWithValue(error.message);
    }
  }
);

// Async thunk — foydalanuvchini o'chirish
export const deleteUser = createAsyncThunk(
  'users/delete',
  async (userId, { rejectWithValue }) => {
    try {
      await fetch(`https://jsonplaceholder.typicode.com/users/${userId}`, {
        method: 'DELETE',
      });
      return userId;  // o'chirilgan id ni qaytaramiz
    } catch (error) {
      return rejectWithValue(error.message);
    }
  }
);

const usersSlice = createSlice({
  name: 'users',
  initialState: {
    list: [],
    status: 'idle',
    error: null,
  },
  reducers: {},
  extraReducers: (builder) => {
    builder
      // fetchUsers
      .addCase(fetchUsers.pending, (state) => {
        state.status = 'loading';
      })
      .addCase(fetchUsers.fulfilled, (state, action) => {
        state.status = 'succeeded';
        state.list = action.payload;
      })
      .addCase(fetchUsers.rejected, (state, action) => {
        state.status = 'failed';
        state.error = action.payload;
      })
      // deleteUser
      .addCase(deleteUser.fulfilled, (state, action) => {
        state.list = state.list.filter((user) => user.id !== action.payload);
      });
  },
});

export const selectAllUsers = (state) => state.users.list;
export const selectUsersStatus = (state) => state.users.status;
export const selectUsersError = (state) => state.users.error;

export default usersSlice.reducer;
```

### UsersList.jsx

```jsx
// src/features/users/UsersList.jsx

import React, { useEffect } from 'react';
import { useSelector, useDispatch } from 'react-redux';
import {
  fetchUsers,
  deleteUser,
  selectAllUsers,
  selectUsersStatus,
  selectUsersError,
} from './usersSlice';

function UsersList() {
  const dispatch = useDispatch();
  const users = useSelector(selectAllUsers);
  const status = useSelector(selectUsersStatus);
  const error = useSelector(selectUsersError);

  // Komponent yuklanganida fetch qilamiz
  useEffect(() => {
    if (status === 'idle') {
      dispatch(fetchUsers());
    }
  }, [status, dispatch]);

  if (status === 'loading') {
    return <div>Yuklanmoqda...</div>;
  }

  if (status === 'failed') {
    return <div>Xato: {error}</div>;
  }

  return (
    <div>
      <h2>Foydalanuvchilar</h2>
      <ul>
        {users.map((user) => (
          <li key={user.id}>
            <strong>{user.name}</strong> — {user.email}
            <button onClick={() => dispatch(deleteUser(user.id))}>
              O'chirish
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}

export default UsersList;
```

---

## 15. RTK Query — zamonaviy data fetching

### RTK Query nima?

RTK Query — Redux Toolkit ning **API management** qismi. U `createAsyncThunk` dan ham qulayroq.

**Imkoniyatlari:**
- Avtomatik kesh (caching)
- Avtomatik loading/error holatlari
- Avtomatik qayta so'rov (refetching)
- Optimistik yangilash

### API yaratish

```js
// src/services/api.js

import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

export const postsApi = createApi({
  reducerPath: 'postsApi',    // store dagi kalit
  baseQuery: fetchBaseQuery({
    baseUrl: 'https://jsonplaceholder.typicode.com',
  }),
  tagTypes: ['Post'],  // kesh teglari (invalidation uchun)

  endpoints: (builder) => ({
    // GET barcha postlar
    getPosts: builder.query({
      query: () => '/posts',
      providesTags: ['Post'],
    }),

    // GET bitta post
    getPost: builder.query({
      query: (id) => `/posts/${id}`,
      providesTags: (result, error, id) => [{ type: 'Post', id }],
    }),

    // POST — yangi post qo'shish
    addPost: builder.mutation({
      query: (newPost) => ({
        url: '/posts',
        method: 'POST',
        body: newPost,
      }),
      invalidatesTags: ['Post'],  // cache ni tozalaydi
    }),

    // DELETE — post o'chirish
    deletePost: builder.mutation({
      query: (id) => ({
        url: `/posts/${id}`,
        method: 'DELETE',
      }),
      invalidatesTags: ['Post'],
    }),
  }),
});

// Avtomatik yaratilgan hook lar
export const {
  useGetPostsQuery,
  useGetPostQuery,
  useAddPostMutation,
  useDeletePostMutation,
} = postsApi;
```

### Store ga ulash

```js
// src/store/store.js

import { configureStore } from '@reduxjs/toolkit';
import { postsApi } from '../services/api';

const store = configureStore({
  reducer: {
    [postsApi.reducerPath]: postsApi.reducer,
    // boshqa reducers...
  },
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().concat(postsApi.middleware),
});

export default store;
```

### Komponentda ishlatish

```jsx
import React from 'react';
import {
  useGetPostsQuery,
  useAddPostMutation,
  useDeletePostMutation,
} from '../services/api';

function Posts() {
  // Query hook
  const { data: posts, isLoading, isError, error } = useGetPostsQuery();

  // Mutation hook lar
  const [addPost, { isLoading: isAdding }] = useAddPostMutation();
  const [deletePost] = useDeletePostMutation();

  const handleAdd = async () => {
    await addPost({
      title: 'Yangi post',
      body: 'Mazmun',
      userId: 1,
    });
  };

  if (isLoading) return <p>Yuklanmoqda...</p>;
  if (isError) return <p>Xato: {error.message}</p>;

  return (
    <div>
      <button onClick={handleAdd} disabled={isAdding}>
        {isAdding ? 'Qo\'shilmoqda...' : 'Post qo\'shish'}
      </button>

      {posts?.slice(0, 5).map((post) => (
        <div key={post.id}>
          <h3>{post.title}</h3>
          <button onClick={() => deletePost(post.id)}>O'chirish</button>
        </div>
      ))}
    </div>
  );
}
```

---

## 16. Xatolardan saqlanish

### ❌ Xato 1: State ni bevosita o'zgartirish (faqat oddiy Redux da)

```js
// ❌ XATO — vanilla Redux da
function reducer(state, action) {
  state.value += 1;  // to'g'ridan-to'g'ri o'zgartirish — XATO
  return state;
}

// ✅ TO'G'RI — vanilla Redux da
function reducer(state, action) {
  return { ...state, value: state.value + 1 };
}

// ✅ RTK da — ikkalasi ham ishlaydi (Immer tufayli)
reducers: {
  increment: (state) => {
    state.value += 1;  // RTK da bu to'g'ri!
  }
}
```

### ❌ Xato 2: Provider ni unutish

```jsx
// ❌ XATO
ReactDOM.createRoot(document.getElementById('root')).render(<App />);

// ✅ TO'G'RI
ReactDOM.createRoot(document.getElementById('root')).render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

### ❌ Xato 3: Store ga reducer qo'shishni unutish

```js
// ❌ XATO — counterSlice yaratdik lekin store ga qo'shmadik
const store = configureStore({
  reducer: {
    // counter yo'q!
  },
});

// ✅ TO'G'RI
const store = configureStore({
  reducer: {
    counter: counterReducer,  // ← albatta qo'shish kerak
  },
});
```

### ❌ Xato 4: useSelector da noto'g'ri yo'l

```js
// Store strukturasi:
// { counter: { value: 5 } }

// ❌ XATO
const count = useSelector((state) => state.value);        // undefined!

// ✅ TO'G'RI
const count = useSelector((state) => state.counter.value);
```

### ❌ Xato 5: Action ni dispatch qilmasdan chaqirish

```jsx
// ❌ XATO — dispatch yo'q
<button onClick={increment()}>+</button>

// ✅ TO'G'RI
<button onClick={() => dispatch(increment())}>+</button>
```

### ❌ Xato 6: Reducer da async ish qilish

```js
// ❌ XATO — reducer sof bo'lishi kerak
reducers: {
  fetchData: async (state) => {
    const data = await fetch('/api/data'); // XATO!
    state.data = data;
  }
}

// ✅ TO'G'RI — createAsyncThunk ishlatish
const fetchData = createAsyncThunk('data/fetch', async () => {
  const response = await fetch('/api/data');
  return response.json();
});
```

---

## 17. Loyiha strukturasi

### Kichik loyiha

```
src/
├── store/
│   └── store.js
├── features/
│   ├── counter/
│   │   ├── counterSlice.js
│   │   └── Counter.jsx
│   └── todos/
│       ├── todosSlice.js
│       └── TodoList.jsx
├── App.jsx
└── main.jsx
```

### O'rta loyiha

```
src/
├── app/
│   └── store.js
├── features/
│   ├── auth/
│   │   ├── authSlice.js
│   │   ├── Login.jsx
│   │   └── authAPI.js       ← API funksiyalari alohida
│   ├── products/
│   │   ├── productsSlice.js
│   │   ├── ProductList.jsx
│   │   ├── ProductCard.jsx
│   │   └── productsAPI.js
│   └── cart/
│       ├── cartSlice.js
│       └── Cart.jsx
├── services/
│   └── api.js               ← RTK Query uchun
├── components/              ← umumiy komponentlar
│   ├── Button.jsx
│   └── Modal.jsx
├── hooks/                   ← custom hooks
│   └── useAuth.js
├── App.jsx
└── main.jsx
```

### Redux DevTools

Browser da Redux ni kuzatish uchun:
1. Chrome/Firefox da **Redux DevTools Extension** o'rnatish
2. RTK bilan `configureStore` ishlatilsa — avtomatik ishlaydi!

DevTools da ko'rish mumkin:
- Har bir action tarixi
- State ning har bir vaqtdagi holati
- "Time travel" — o'tgan holatlarga qaytish

---

## 18. Qisqacha takrorlash

### Asosiy tushunchalar jadvali

| Tushuncha | Nima | Qaerda yoziladi |
|-----------|------|-----------------|
| **Store** | Markaziy xotira | `store.js` |
| **Slice** | State qismi + reducers | `xxxSlice.js` |
| **Action** | "Nima sodir bo'ldi?" xabari | `createSlice` avtomatik yaratadi |
| **Reducer** | State ni yangilash logikasi | `createSlice` > `reducers` |
| **Thunk** | Async operatsiyalar | `createAsyncThunk` |
| **useSelector** | State ni o'qish | Komponent ichida |
| **useDispatch** | Action yuborish | Komponent ichida |
| **Provider** | Store ni ilovaga ulash | `main.jsx` |

### Minimal Redux Toolkit Workflow

```
1. npm install @reduxjs/toolkit react-redux

2. createSlice()    → slice yaratish
      ↓
3. configureStore() → store yaratish (slice reducer ni qo'shish)
      ↓
4. <Provider>       → ilovani o'rash
      ↓
5. useSelector()    → komponentda o'qish
6. useDispatch()    → komponentda yozish
```

### Eslab qolish kerak bo'lgan narsalar

```js
// 1. Slice
const mySlice = createSlice({ name, initialState, reducers });

// 2. Store
const store = configureStore({ reducer: { key: mySlice.reducer } });

// 3. Provider
<Provider store={store}><App /></Provider>

// 4. Komponentda o'qish
const value = useSelector((state) => state.key.field);

// 5. Komponentda yozish
const dispatch = useDispatch();
dispatch(mySlice.actions.myAction(payload));
```

---

## Keyingi qadamlar

1. **Counter** misolini o'zingiz yozib ko'ring
2. **Todo List** misolini kengaytiring (edit funksiyasi qo'shing)
3. **API** bilan ishlashni mashq qiling (JSONPlaceholder API)
4. **RTK Query** ni o'rganib, oddiy `createAsyncThunk` bilan solishtiring
5. **Redux DevTools** ni o'rnatib, action lar oqimini kuzating

---

*Ushbu qo'llanma Redux Toolkit 2.x va React 18+ uchun yozilgan.*
*Savollar bo'lsa — har bir bo'limni qayta o'qing va amaliy misollarni ishlang.*
