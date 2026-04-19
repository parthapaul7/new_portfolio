<template>
  <main id="home">
    <!-- <img src="@/assets/images/arrow5.png" alt="arrow5" class="arrow5" />
    <img src="@/assets/images/arrow4.png" alt="arrow4" class="arrow4" />
    <img src="@/assets/images/arrow3.png" alt="arrow3" class="arrow3" />
    <img src="@/assets/images/arrow2.png" alt="arrow2" class="arrow2" />
    <img src="@/assets/images/arrow1.png" alt="arrow1" class="arrow1" /> -->
    <div class="mainTexts">
      <div class="text"> Hey <br>i'm partha <br> 
      <div class="typing-demo"></div>
      <div class="homeButtons">
      <a href="#aboutMe">
      <button-filled name="<AboutMe/>" />     
      </a>
      <a href="#contact">
      <button-outline name="<ContactMe/>" />
      </a>
      </div> 
      </div>
      <div class="mainLogo">
        <img src="@/assets/images/mainlogo.svg" alt="bigLogo" />
      </div>
    </div>
  </main>
</template>

<script>
import ButtonFilled from "../buttons/ButtonFill.vue";
import ButtonOutline from "../buttons/ButtonOutline.vue";
export default {
  name: "Home",
  components: {
    ButtonOutline,
    ButtonFilled,
  },
};
</script>

<style scoped>
main {
  width: 100vw;
  position: relative;
  min-height: calc(100vh - 70px);
  overflow: hidden;
  z-index: 50;
  margin-top: 70px;
  background-color: var(--primary-dark);
}

.mainTexts {
  display: flex;
  margin-top: 80px;
}
.text{
    width: 55%;
    z-index: 1;
    color: white;
    padding-left: 8vw;
    font-size: 80px;
    text-transform: capitalize;
}
.mainLogo{
    width: 45%;
    z-index: 1;
    padding-right: 1rem;
}
.mainLogo img{
    width: 100%;
}

.homeButtons{
    display: flex;
    justify-content: space-between;
    margin-top: 5rem;
    width: 50%;
}
a{
  text-decoration: none;
}

@media screen and (max-width: 768px) {
  main{
    min-height: fit-content;
    height: fit-content;
    margin-top: 0;
  }
  .mainTexts {
    flex-direction: column-reverse;
    align-items: center;
    margin-left: 5%;
  }
  .text{
    width: 100%;
    font-size: 40px;
  }
  .mainLogo{
    width: 100%;
  }
  .homeButtons{
    width: 80%;
    margin-top: 2rem;
  }
}

/* tying anaimtion */
.typing-demo {
  content: "";
  width: 12ch;
  animation: typing 10s steps(12) infinite alternate, blink 1s infinite alternate;
  white-space: nowrap;
  overflow: hidden;
  border-right: 3px solid;
  font-size: 0.8em;
  color: white;
  margin-top: 1rem;
}
.typing-demo::after {
  width: 12ch;
  content: "";
  animation: typing 10s  infinite, blink 1s infinite alternate;
}


@keyframes typing {
  100% {
    opacity: 100;
    width: 0;
    content: "DFT / MLIP";
  }
  83% {
    opacity: 100;
    width: 100%;
    content: "DFT / MLIP";
  }
  66% {
    opacity: 100;
    width: 0;
    content: "DFT / MLIP";
  }
  65% {
    content: "Machine Learning";
  }
  50% {
    opacity: 100;
    width: 100%;
    content: "Machine Learning";
  }
  34% {
    opacity: 100;
    width: 0;
    content: "Machine Learning";
  }
  33%{
    content: "Material Science";
  }
  17%{
    opacity: 100;
    width: 100%;
    content: "Material Science";
  }
  0% {
    opacity: 100;
    width: 0;
    content: "Material Science";
  }
}
    
@keyframes blink {
  50% {
    border-color: transparent
  }
}
 /* code for animatins */
/* main > img {
  position: absolute;
}
.arrow1 {
  right: 0vw;
  bottom: -90vh;
  width: 50%;
  z-index: 0;
  animation: moveup1 8s infinite linear;
  animation-delay: 3s;
}
.arrow2 {
  right: -5vw;
  bottom: -60vh;
  width: 20%;
  z-index: 2;
  animation: moveup2 8s infinite linear;
  animation-delay: 3s;
}
.arrow3 {
  left: 5vw;
  bottom: -60vh;
  width: 35%;
  z-index: 0;
  animation: moveup3 8s infinite linear;
  animation-delay: 3s;
}
.arrow4 {
  left: 10vw;
  bottom: -60vh;
  width: 10%;
  z-index: 2;
  animation: moveup4 8s infinite linear;
  animation-delay: 3s;
}
.arrow5 {
  right: 25vw;
  bottom: -60vh;
  width: 15%;
  z-index: 2;
  animation: moveup5 8s infinite linear;
  animation-delay: 3s;
}


@keyframes moveup1 {
  0% {
    transform: translateY(0);
  }
  30% {
    transform: translateY(-190vh);
  }
  100% {
    transform: translateY(-190vh);
  }
}
@keyframes moveup2 {
  0% {
    transform: translateY(0);
  }
  35% {
    transform: translateY(0vh);
  }
  65% {
    transform: translateY(-190vh);
  }
  100%{
    transform: translateY(-190vh);
  }
}
@keyframes moveup3 {
  0% {
    transform: translateY(0);
  }
  20% {
    transform: translateY(0vh);
  }
  50% {
    transform: translateY(-190vh);
  }
  100%{
    transform: translateY(-190vh);
  }
}
@keyframes moveup4 {
  0% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(0vh);
  }
  80% {
    transform: translateY(-190vh);
  }
  100%{
    transform: translateY(-190vh);
  }
}
@keyframes moveup5 {
  0% {
    transform: translateY(0);
  }
  60% {
    transform: translateY(0vh);
  }
  90%{
    transform: translateY(-190vh);
  }
  100% {
    transform: translateY(-190vh);
  }
} */
</style>
