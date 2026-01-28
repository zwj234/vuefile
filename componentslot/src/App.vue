<template>
    <div>
        <AppSlot>
            <template #header>
                <h1>这是header</h1>
            </template>

            <template #default>
              <p>这是main</p>
            </template>

            <template #footer>
              <p>这是footer</p>
            </template>
        </AppSlot>
    </div>
</template>
<script>
import AppSlot from './components/AppSlot.vue'
export default {
    components: {
        AppSlot
    }
}
</script> 
