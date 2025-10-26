<script setup>
const { data : transactions, error } = await useFetch(
  "http://localhost:8000/api/transactions/"
);
console.log(transactions);
</script>

<template>
  <h1>Bienvenue sur Invest !</h1>
  <div v-if="transactions">
    <ul>
      <li v-for="transaction in transactions" :key="transaction.value.id">
        {{ transaction.context }} - {{ transaction.amount }} €
      </li>
    </ul>
  </div>
  <div v-else-if="error">
    <p>Erreur lors du chargement des transactions : {{ error.message }}</p>
  </div>
  <div v-else>
    <p>Aucune transaction...</p>
  </div>
</template>
