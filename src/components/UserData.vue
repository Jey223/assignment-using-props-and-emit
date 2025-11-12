<template>
   <form @submit.prevent="addList">
        <div>
            <label>Name:</label>
            <input type="text" v-model="name" />
        </div>
        <div>
            <label>Age:</label>
            <input type="text" v-model="age" />
        </div>
        <div>
            <button>
                Add Details
            </button>
        </div>
   </form>
</template>

<script>
export default {
     emits:['add-list'],
    data(){
        return {
            name: '',
            age: '',
        }
    },
    methods: {
        addList() {
            this.$emit('add-list', this.name, this.age)
        }
    }
}
</script>