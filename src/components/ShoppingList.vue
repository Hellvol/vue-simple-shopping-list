<template>
  <div class="comp">
    <h1>My shopping list 🛒</h1>
    <form class="form-container" @submit.prevent="addItem(newItem)">
      <input
        type="text"
        class="item-input qty"
        placeholder="qtd"
        v-model="newItem.qtd"
      />
      <input
        type="text"
        class="item-input"
        placeholder="Add item"
        v-model="newItem.label"
      />
      <button
        class="add-btn"
        type="submit"
        :disabled="!newItem.qtd || !newItem.label"
      >
        Add
      </button>
    </form>
    <ul>
      <li v-for="item in itemList" :key="item.id" class="">
        <div class="item-row">
          <div class="button-set">
            <button
              class="circular-btn grabbed"
              :class="{ 'grabbed-disabled': item.done }"
              @click="item.done = !item.done"
            >
              ✓
            </button>
            <button class="circular-btn remove" @click="removeItem(item.id)">
              ✕
            </button>
          </div>
          <div class="item-description" :class="{ done: item.done }">
            <span class="item-label"> {{ item.qtd }} </span>
            <span v-if="pt" class="item-label"> {{ item.label_pt }}</span>
            <span v-else class="item-label"> {{ item.label }}</span>
          </div>
          <div class="item-price">
            <div v-if="editing !== item.id">
              <span class="price-tag"> {{ formatPrice(item.price) }} </span>
              <button class="add-btn" @click="editing = item.id">Edit</button>
            </div>
            <div v-else>
              <form @submit.prevent="updatePrice(item)">
                <input
                  type="text"
                  class="item-input"
                  v-model="newPrice"
                  :placeholder="formatPrice(item.price)"
                />
                <button class="add-btn ok" type="submit">OK</button>
              </form>
            </div>
          </div>
        </div>
      </li>
    </ul>
    <div class="list-total">
      <span>Current: {{ formatPrice(currentPrice()) }}</span>
      <span> - </span>
      <span>Remaining : {{ formatPrice(remainingPrice()) }}</span>
      <span> - </span>
      <span>Total: {{ formatPrice(totalPrice()) }}</span>
    </div>
    <!-- <pre class="comp">
        {{ itemList.toReversed() }}
    </pre> -->
  </div>
</template>

<script>
export default {
  name: "ShoppingList",
  data() {
    return {
      lastId: 0,
      itemList: [],
      pt: false, //TODO: translation feature
      editing: -1,
      newItem: {
        qtd: "",
        label: "",
      },
      newPrice: "",
    };
  },
  mounted() {
    this.itemList = itemList.toReversed();
    this.lastId = this.itemList.length;
  },
  methods: {
    formatPrice(value) {
      return `$ ${(value / 100).toFixed(2)}`;
    },

    totalPrice() {
      return this.itemList.reduce((total, item) => {
        return total + (item.price || 0);
      }, 0);
    },

    remainingPrice() {
      return (
        this.totalPrice() -
        this.itemList
          .filter((item) => item.done)
          .reduce((total, item) => total + (item.price || 0), 0)
      );
    },

    currentPrice() {
      return this.itemList.reduce((total, item) => {
        return total + (item.done ? item.price || 0 : 0);
      }, 0);
    },

    addItem(newItem) {
      this.itemList.unshift({
        id: this.lastId + 1,
        qtd: newItem.qtd,
        label: newItem.label,
        label_pt: newItem.label,
        done: false,
        price: null,
      });
      this.lastId++;
      this.newItem = { qtd: "", label: "" };
    },

    removeItem(id) {
      const index = this.itemList.findIndex((item) => item.id === id);
      if (index !== -1) {
        this.itemList.splice(index, 1);
      }
    },

    updatePrice(item) {
      const parsed = parseFloat(this.newPrice) * 100;
      if (!isNaN(parsed)) {
        item.price = parsed;
      }
      this.newPrice = "";
      this.editing = -1;
    },
  },
};
const itemList = [
  {
    id: 1,
    qtd: "3l",
    label: "milk",
    label_pt: "leite",
    done: false,
    price: null,
  },
  {
    id: 2,
    qtd: "12",
    label: "eggs",
    label_pt: "ovos",
    done: false,
    price: 3445,
  },
  {
    id: 3,
    qtd: "1 bottle",
    label: "shampoo",
    label_pt: "shampoo",
    done: false,
    price: 1000,
  },
  {
    id: 4,
    qtd: "1",
    label: "frying pan",
    label_pt: "frigideira",
    done: false,
    price: 5000,
  },
];
</script>

<style scoped>
.comp {
  background-color: #212121;
  color: whitesmoke;
  font-family: "Lucida Sans Unicode", "Lucida Grande", sans-serif;
  text-align: left;
}

.done {
  text-decoration: line-through;
  color: #616161;
}

.list-total {
  text-align: right;
  width: 80%;
  border-top: 1px solid gray;
  margin-top: 10px;

  span {
    line-height: 50px;
    font-size: 1.7em;
  }
}

div.item-row {
  display: flex;
  align-items: center;

  width: 90%;

  div.button-set {
    flex: none;
    margin-right: 16px;
  }

  div.item-price {
    flex: none;
    margin-left: auto;
    align-items: center;
    justify-content: flex-end;
    .price-tag {
      font-family: monospace;
      font-size: 1.4em;
    }
  }

  button {
    margin-left: 10px;
  }

  &:hover {
    background: #313131;
  }
}

button {
  &.add-btn {
    font-size: 1em;
    line-height: 2em;
    width: 90px;
    color: whitesmoke;
    background-color: rebeccapurple;
    border: none;
    transition: all 0.4s ease;
  }

  &:disabled {
    background-color: #767676;
    color: silver;
  }

  &.circular-btn {
    width: 30px;
    height: 30px;
    border-radius: 30px;
    background: #212121;
  }

  &.remove {
    border: 1px solid tomato;
    color: tomato;

    &:hover {
      background-color: tomato;
      color: whitesmoke;
    }
  }

  &.grabbed {
    border: 1px solid palegreen;
    color: palegreen;

    &:hover {
      background-color: palegreen;
      color: green;
    }
  }

  &.remove {
    border: 1px solid tomato;
    color: tomato;

    &:hover {
      background-color: tomato;
      color: whitesmoke;
    }
  }

  &.ok {
    border: 1px solid deepskyblue;
    color: deepskyblue;

    &:hover {
      background-color: deepskyblue;
      color: whitesmoke;
    }
  }

  &.grabbed-disabled {
    border: 1px solid #616161;
    color: #616161;

    &:hover {
      background-color: #212121;
      color: #616161;
    }
  }
}

.item-input {
  width: 250px;
  background: transparent;
  border: none;
  border-bottom: 2px solid #616161;
  color: whitesmoke;
  font-size: 1.4em;

  &::placeholder {
    color: #313131;
  }

  &.qty {
    width: 80px;
  }
}

.form-container {
  margin: 0 auto;
  height: 50px;
  display: flex;
}
</style>
