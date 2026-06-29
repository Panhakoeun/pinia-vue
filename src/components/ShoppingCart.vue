<template>
  <div class="section">
    <h2>Products</h2>

    <div class="card" v-for="product in cart.products" :key="product.id">
      <div>
        <h3>{{ product.name }}</h3>

        <p>${{ product.price }}</p>
      </div>

      <button @click="cart.addToCart(product)">Add</button>
    </div>

    <h2>Shopping Cart</h2>

    <div class="card" v-for="item in cart.cart" :key="item.id">
      <span>{{ item.name }}</span>

      <button class="delete" @click="cart.removeFromCart(item.id)">Remove</button>
    </div>

    <div class="stats">
      <h3>Total Items: {{ cart.totalItems }}</h3>

      <h3>Total Price: ${{ cart.totalPrice }}</h3>
    </div>

    <button class="reset" @click="cart.clearCart()">Clear Cart</button>
  </div>
</template>

<script setup>
import { useCartStore } from '../stores/cartStore'

const cart = useCartStore()
</script>
