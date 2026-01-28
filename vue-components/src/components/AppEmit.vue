    <template>
        <div>
            <h1>{{tittle}}</h1>
            <button @click="$emit('enlarge-text')"></button>
        </div>
    </template>
    <script>
    export default {
        data(){
            return{
                posts: [
                    {id: 1, title: '标题1'},
                    {id: 2, title: '标题2'},
                    {id: 3, title: '标题3'},
                ],
                lastSize: 1
            }
        },

        props:["tittle"],
        emits: ['enlarge-text']
    }
    </script>