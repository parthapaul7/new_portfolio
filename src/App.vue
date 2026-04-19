<template>
  <div>
    <span>Hi this is partha</span>
    <Navbar/>
    <Home/>
    <AboutMe/>
    <ProjectPage/>
    <Contact/>
  </div>
</template>

<script>
import Navbar from './components/navbar/Navbar.vue'
import Home from './components/home/Home.vue'
import ProjectPage from './components/projects/ProjectPage.vue'
import AboutMe from './components/about/AboutMe.vue'
import Contact from './components/contact/contact.vue'
export default {
  name: 'App',
  components: {
    Navbar,
    Home,
    ProjectPage,
    AboutMe,
    Contact
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Roboto+Mono&family=Roboto:wght@100&display=swap');

:root{
  --nav-blue:#21325E;
  --primary-dark:#1D1D1D;
  --primary-blue:#3E497A;
  --primary-yellow:#F1D00A;
}
#app {
  margin: 0;
  padding: 0;
  border: 0;
}
body{
  margin: 0;
  font-family: 'Roboto Mono', monospace;
  background-color: var(--primary-dark);
  width: 100vw;

  overflow-x: hidden;
  color: white;
}
</style>