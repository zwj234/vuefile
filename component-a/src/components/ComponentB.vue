<template>
<div>message from App to componentB:{{ message }}</div>

</template>
<script>
export default {
    inject: ['message'],
}
</script>
