<template>
    <div class="Column">
        <Cards v-for="SideBar in SideBar" :key="SideBar.id" :SideBar="SideBar"/>
        <Cards />
        <Categories/>
        <Social/>
    </div>
</template>

<script>
import Cards from "./Cards.vue";
import Card from "./Card.vue";
import Categories from "./Categories.vue";
import Social from "./Social.vue";
    export default {
        components: {
            Cards,
            Card,
            Categories,
            Social,
        },
        props:{
            SideBar: {
                type: Array,
                required:true
            },
            Card:{
                type: Array,
                required:true
            }
        }
    }
</script>

<style  scoped>
    .Column{
        grid-template-columns: repeat(1, 270px);
    }
</style>