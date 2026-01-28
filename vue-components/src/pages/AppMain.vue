<template>
    <div class = "main">
        <h3 style="text-align: center;">AppMain</h3>
        <AppArticle />
        <AppArticle />
    </div>
</template>
<script>
import AppArticle from './AppArticle.vue'
export default {
    components: {
        AppArticle
    }
}

</script>
<style scoped>
    .main{
        float: left;
        width: 70%;
        height: 600px;
        border: 5px solid #999;
        box-sizing: border-box;
    }
</style>
