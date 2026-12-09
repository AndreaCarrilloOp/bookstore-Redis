<template>
  <section class="hero">
    <h1>Bookstore</h1>
    <div class="cards">
      <router-link to="/book" class="link-card">
        <img src="../assets/books.webp" alt="" width="960" height="540" />
        <strong>Libros</strong>
      </router-link>
      <router-link to="/author" class="link-card">
        <img src="../assets/authors.webp" alt="" width="960" height="540" />
        <strong>Autores</strong>
      </router-link>
      <router-link to="/publisher" class="link-card">
        <img src="../assets/publishers.webp" alt="" width="960" height="540" />
        <strong>Editoriales</strong>
      </router-link>
    </div>
  </section>
</template>
