<template>
    <user-data @add-list="addDataList"></user-data>
    <active-user 
    v-for="friend in friendList" 
    :key="friend.id"
    :name="friend.name"
    :age="friend.age"></active-user>
</template>

<script>
    export default {
        data(){
            return {
                friendList: [
                    {
                     id:'julie',
                     name:'Julie Udoh',
                     age: 27,
                    },
                    {
                     id:'james',
                     name:'James Sanny',
                     age: 37,
                    }
                ]
                
            }
        },
        methods: {
            addDataList(name, age) {
                const data = {
                    id: new Date().toISOString(),
                    name: name,
                    age: age,
                };
                this.friendList.push(data)
            }   
        }
    }
</script>


<style >
    section, form{
        padding: 20px;
        text-align: center;
        box-shadow: 10px;
         border: 2px solid navy;
    }
    div, label{
        margin-bottom: 20px;
        font-size: 1.2rem;
    }
    h3, h2{
        font-size: 1.5rem;
        color: navy;
        border-bottom: 2px solid black;
        padding:12px;
    }
    button{
        padding: 15px 20px;
        background: Blue;
        color:aliceblue;
        border:none;
    }
    input{
        padding: 10px;
        border:2px solid black
    }
</style>