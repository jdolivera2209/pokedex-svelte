<script>
  let { pokemon } = $props();
</script>

<div class="card">
  <span class="numero">#{pokemon.id}</span>
  <img
    src={pokemon.sprites.other['official-artwork'].front_default ?? pokemon.sprites.front_default}
    alt={pokemon.name}
  />
  <h2>{pokemon.name}</h2>
  <div class="tipos">
    {#each pokemon.types as t}
      <span class="tipo {t.type.name}">{t.type.name}</span>
    {/each}
  </div>
  <p>Altura: {pokemon.height / 10} m · Peso: {pokemon.weight / 10} kg</p>
</div>