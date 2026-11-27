<script>
  import PokemonCard from './lib/PokemonCard.svelte';

  const LIMITE = 12;
  let pokemones = $state([]);
  let pagina = $state(1);
  let busqueda = $state('');
  let cargando = $state(false);
  let error = $state('');

  // Trae una página de pokémon y luego el detalle de cada uno
  async function cargarPagina() {
    cargando = true;
    error = '';
    try {
      const offset = (pagina - 1) * LIMITE;
      const res = await fetch(`https://pokeapi.co/api/v2/pokemon?limit=${LIMITE}&offset=${offset}`);
      const data = await res.json();
      pokemones = await Promise.all(data.results.map((p) => fetch(p.url).then((r) => r.json())));
    } catch {
      error = 'No se pudo conectar con la PokeAPI';
    }
    cargando = false;
  }

  // Busca un pokémon por nombre o número
  async function buscar(e) {
    e.preventDefault();
    if (!busqueda.trim()) return cargarPagina();
    cargando = true;
    error = '';
    try {
      const res = await fetch(`https://pokeapi.co/api/v2/pokemon/${busqueda.trim().toLowerCase()}`);
      if (!res.ok) throw new Error();
      pokemones = [await res.json()];
    } catch {
      error = `No se encontró "${busqueda}"`;
      pokemones = [];
    }
    cargando = false;
  }

  function cambiarPagina(n) {
    pagina += n;
    busqueda = '';
    cargarPagina();
  }

  cargarPagina();
</script>

<svelte:head>
  <title>Pokédex Svelte</title>
</svelte:head>

<h1 class="title">Pokédex Svelte</h1>

<div class="contenedor">
  <form class="buscador" onsubmit={buscar}>
    <input bind:value={busqueda} placeholder="Nombre o número (ej: pikachu, 25)" />
    <button class="boton" type="submit">Buscar</button>
  </form>

  <div class="botones">
    <button class="boton" onclick={() => cambiarPagina(-1)} disabled={pagina === 1}>Anterior</button>
    <span>Página {pagina}</span>
    <button class="boton" onclick={() => cambiarPagina(1)}>Siguiente</button>
  </div>

  {#if cargando}
    <p class="mensaje">Cargando...</p>
  {:else if error}
    <p class="mensaje error">{error}</p>
  {:else}
    <div class="grid">
      {#each pokemones as pokemon (pokemon.id)}
        <PokemonCard {pokemon} />
      {/each}
    </div>
  {/if}
</div>