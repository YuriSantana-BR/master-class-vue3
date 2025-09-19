<template>
  <div class="card bg-base-300 w-96 shadow-sm">
    <figure>
      <img
        src="https://img.daisyui.com/images/stock/photo-1606107557195-0e29a4b5b4aa.webp"
        alt="Shoes"
      />
    </figure>
    <div class="card-body">
      <h2 class="card-title">{{ nomeProduto }}</h2>
      <p>
        {{ descricaoProduto }}
      </p>
      <div class="card-actions justify-end">
        <button class="btn btn-primary" @click="mudarNome">MUDAR NOME</button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const nomeProduto = ref('Tennis Nike')

const descricaoProduto = ref('Tenis para corrida, super confortável e com alta tecnologia')

function mudarNome() {
  nomeProduto.value = 'PROMOÇÃO TENIS NIKE'
}
</script>
