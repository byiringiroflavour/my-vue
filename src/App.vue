<template>
  <div>
    <Student :student="students" />
  </div>
</template>

<script>
import Student from "./components/Student.vue"

export default {
  components: { Student },
  data() {
    return {
      students: [
        { name: "Favor", age: 18, class: "Senior 5" },
        { name: "Esther", age: 17, class: "Senior 4" },
        { name: "Paccy", age: 19, class: "Senior 6" }
      ]
    }
  }
}
</script>
