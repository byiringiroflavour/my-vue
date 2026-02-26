<template>
  <table border="1">
    <thead>
      <tr>
        <th>Name</th>
        <th>Age</th>
        <th>Class</th>
      </tr>
    </thead>

    <tbody>
      <tr v-for="(std, index) in student" :key="index">
        <td>{{ std.name }}</td>
        <td>{{ std.age }}</td>
        <td>{{ std.class }}</td>
      </tr>
    </tbody>
  </table>
</template>

<script>
export default {
  name: "Student",
  props: {
    student: {
      type: Array,
      required: true
    }
  }
}
</script>
r