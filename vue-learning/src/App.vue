<script setup>
import { computed, createApp, nextTick, reactive } from "vue";
import { ref } from "vue";

const app = createApp({
  data() {
    return {
      count: 0,
    };
  },
});

app.config.errorHandler = (err) => console.log(err);

app.component("test", app);

app.mount("#app");

const msg = "Yatta!!!";

let dynamicId = 1;

let isButtonDisabled = false;

const objectOfAttrs = {
  id: "container",
  class: "wrapper",
  style: "background-color:green; width: 100px; height: 100px;",
};

const number = 1;
const itsOk = true;

let seen = true;

const counts = ref(0);

console.log(counts);
console.log(counts.value);

counts.value++;
console.log(counts.value);

const obj = ref({
  nested: { count: 0 },
  arr: ["asu", "asi"],
});

function mutateDeeply() {
  obj.value.nested.count++;
  obj.value.arr.push("tot");
}

mutateDeeply();
console.log(obj);

async function increment() {
  count.value++;
  await nextTick();
}

const state = reactive({ count: 0 });

let { count } = state;

function testReactivity(args) {
  console.log(args);
  return args;
}

count++;

console.log(testReactivity(count));

const counting = ref(0);
const states = reactive({
  counting,
});

console.log(states.counting);

states.counting = 1;
console.log(counting.value);

const otherCount = ref(2);

states.counting = otherCount;
console.log(states.counting);
console.log(counting.value);

const books = reactive([ref("Anak"), ref("Ngentot")]);

console.log(books);

// No unwraping cause Map / Array

// need .value here
console.log(books[0].value);

const map = reactive(
  new Map([
    ["count", ref(0)],
    ["kontol", ref("Keluarga kontol")],
  ])
);

// need .value here
console.log(map.get("kontol").value);

const count2 = ref(0);
const obj2 = { id: ref(1) };

const { id } = obj2;

const author = reactive({
  name: "Jhonny Yes Papa",
  books: ["kontol", "titi", "kanjut", "babi"],
});

const publishedBooksMessage = computed(() => {
  return author.books.length > 0 ? "Yes" : "No";
});

const firstName = ref("Jhon");
const lastName = ref("Doe");

const fullName = computed({
  get() {
    return firstName.value + " " + lastName.value;
  },
  set(newValue) {
    [firstName.value, lastName.value] = newValue.split(" ");
  },
});

fullName.value = "Kontol lodon";
console.log(fullName.value);

const count3 = ref(2);

// const alwaysSmall = computed((previous) => {
//   if (count3.value <= 3) {
//     return count3.value;
//   }

//   return previous;
// });

const alwaysSmall = computed({
  get(previous) {
    if (count3.value <= 3) {
      return count3.value;
    }

    return previous;
  },
  set(newValue) {
    count3.value = newValue * 2;
  },
});

console.log(alwaysSmall.value); // 2
count3.value = 4;
console.log(alwaysSmall.value); // tetap 2, karena >3
alwaysSmall.value = 5;
console.log(count3.value); // setter jalan → 10

const memoValue = computed((previous) => {
  console.log("previous:", previous);
  console.log("count:", count3.value);

  if (count3.value > 5) {
    return previous;
  }

  return count3.value;
});

count3.value = 1;
console.log(memoValue.value); // -> 1

count3.value = 3;
console.log(memoValue.value); // -> 3

count3.value = 6;
console.log(memoValue.value); // -> tetap 3 (karena count > 5)

const activeClass = ref("active");

const count4 = ref(0);

function warn(message, event) {
  if (event) event.preventDefault();
  alert(message);
}

let message = '';
</script>

<template>
  <section>
    <!-- <div id="app">
      <button @click="count++">{{ count }}</button>
      <p>Count is : {{ count }}</p>
    </div> -->

    <span>Message: {{ msg }}</span>
    <p>Using v-html directive: <span style="color: red" v-html="msg"></span></p>

    <div v-bind:id="dynamicId"></div>
    <div :id="dynamicId"></div>

    <button :disabled="isButtonDisabled">
      Is Disabled {{ isButtonDisabled }}
    </button>

    <div v-bind="objectOfAttrs"></div>

    <div>
      <p>{{ number + 1 }}</p>
      <p>{{ itsOk ? "Yes" : "No" }}</p>
      <p>{{ msg.split("").reverse().join("") }}</p>
    </div>

    <p v-if="seen">Now you see me!</p>

    <!-- <button @click="count++">{{ count }}</button> -->
    <button @click="increment">{{ counts }}</button>

    <button @click="state.count++">
      {{ state.count }}
    </button>

    {{ count2 + 1 }}
    <!-- {{ obj2.id + 1 }} -->
    {{ id + 1 }}

    <p>{{ publishedBooksMessage }}</p>

    <button @click="count4++">{{ count4 }}</button>

    <button @click="warn('Form cannot be submitted yet.', $event)">
      Submit
    </button>

    <button @click="(event) => warn('Form cannot be submmited yet.', event)">
      Submit
    </button>

    <a @click.stop="warn('Kontol')">asd</a>

    <form action="">
      <div>
        <p>Message is : {{ message }}</p>
        <input v-model="message" placeholder="edit me" />
      </div>
    </form>
  </section>
</template>

<style scoped></style>
