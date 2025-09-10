<template>
  <div>
    <h1>Página Inicial</h1>
    <p>Bem-vindo à Home!</p>
  </div>
</template>

<template>
  <div>
    <h1>Sobre</h1>
    <p>Essa é a página About.</p>
  </div>
</template>

<template>
  <div>
    <nav>
     
      <router-link to="/">Home</router-link> | 
      <router-link to="/about">About</router-link>
    </nav>


    <router-view></router-view>
  </div>
</template>
