<template>
    <!--事件抛出-->
    <!--<div :style="{fontSize: lastsize + 'em'}">
        <AppEmit v-for="post in posts" :key="post.id" :tittle="post.title"></AppEmit>
    </div>-->
    <!--动态组件-->
    <div>
        <component :is="currentComponent"></component>
        <button @click="changComponent">切换组件</button> 
    </div>

</template>
<script>
//import AppHeader from './pages/AppHeader.vue'
//import AppMain from './pages/AppMain.vue'
//import AppAside from './pages/AppAside.vue'
import ComponentA from './components/ComponentA.vue'
import ComponentB from './components/ComponentB.vue'
export default {
    data() {
        return {
            currentComponent: 'ComponentA'
        }
    },
    components: { 
        //AppHeader,
        //AppMain,
        //AppAside，
        ComponentA,
        ComponentB,
    },
    methods:{
        changComponent(){
            this.currentComponent = this.currentComponent == 'ComponentA' ? 'ComponentB' : 'ComponentA'
        }

    }
}
</script>
<style>
</style>