template
<template>
    <div class = "aside">
        <h3 style="text-align: center;">AppAside</h3>
        <AppItem />
        <AppItem />
        <AppItem />
    </div>
</template>
<script>
import AppItem from './AppItem.vue'
export default {
    components: {
        AppItem
    }
}

</script>
<style scoped>
    .aside{
        float: right;
        width: 30%;
        height: 600px;
        border: 5px solid #999;
        box-sizing: border-box;
        border-left: 0px;
    }
</style>

