<template>
  <div class="app">
    <header class="header">
      <img src="https://img.freepik.com/free-photo/interior-shot-cafe-with-chairs-near-bar-with-wooden-tables_181624-1669.jpg?semt=ais_hybrid&w=740&q=80" alt="">
      <button>Заказать</button>
    </header>
    <MainRow></MainRow>
  </div>
</template>

<script>
import MainRow from './components/MainRow.vue';
export default {
  name: 'App',
  components: {
    MainRow
  },
  props: {
    
  },
  data() {
    return {
      
    }
  },
  computed: {
    
  },
  methods: {
    
  },
  mounted() {
    
  }
}
</script>

<style >


.header{
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 160px;
}
.header img{
  position: absolute;
  width: 100%;
  height: 100%;
  object-fit: cover; 
  object-position: center;
 top: 0;
  left: 0;
  z-index: -1; 
   filter: brightness(0.4);
  

}

.header button{
  border: white 2px solid;
  color: wheat;
  min-width: 140px;
  width: 400px;
  height: 50px;
  margin:20%;
  display: flex;
   justify-content: center;
   font-size: 18px;
  align-items: center;
  border-radius: 8px;
}





















* {
	padding: 0px;
	margin: 0px;
	border: none;
}

*,
*::before,
*::after {
	box-sizing: border-box;
}



a, a:link, a:visited  {
    text-decoration: none;
}

a:hover  {
    text-decoration: none;
}



aside, nav, footer, header, section, main {
	display: block;
}

h1, h2, h3, h4, h5, h6, p {
    font-size: inherit;
	font-weight: inherit;
}

ul, ul li {
	list-style: none;
}

img {
	vertical-align: top;
}

img, svg {
	max-width: 100%;
	height: auto;
}

address {
  font-style: normal;
}



input, textarea, button, select {
	font-family: inherit;
    font-size: inherit;
    color: inherit;
    background-color: transparent;
}

input::-ms-clear {
	display: none;
}

button, input[type="submit"] {
    display: inline-block;
    box-shadow: none;
    background-color: transparent;
    background: none;
    cursor: pointer;
}

input:focus, input:active,
button:focus, button:active {
    outline: none;
}

button::-moz-focus-inner {
	padding: 0;
	border: 0;
}

label {
	cursor: pointer;
}

legend {
	display: block;
}

input[type='file'] {
	max-width: 100%;
}


</style>