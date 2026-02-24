<template>
  <div class="instruments">
    <h2>Instruments from Supabase</h2>
    <ul>
      <li v-for="instrument in instruments" :key="instrument.id">
        {{ instrument.name }}
      </li>
    </ul>
  </div>
</template>

<script>
import { supabase } from '../lib/supabaseClient'

export default {
  data() {
    return {
      instruments: []
    }
  },
  async mounted() {
    const { data, error } = await supabase
      .from('instruments')
      .select('*')
    if (error) {
      console.error(error)
    } else {
      this.instruments = data
    }
  }
}
</script>

<style>
.instruments {
  border: dashed black 1px;
  display: inline-block;
  margin: 10px;
  padding: 10px;
  background-color: lightyellow;
}
</style>
