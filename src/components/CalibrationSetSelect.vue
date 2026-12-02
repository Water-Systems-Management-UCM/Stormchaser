<template>
  <!-- Reference year selector - only shown when the model area has more than one calibration set -->
  <v-select
      v-if="$store.getters.has_multiple_calibration_sets"
      v-model="selected_calibration_set"
      :items="calibration_sets"
      item-title="title"
      item-value="value"
      :label="label"
      :disabled="disabled"
      :hint="hint"
      persistent-hint
      density="compact"
      variant="outlined"
      class="sc_calibration_set_select"
  ></v-select>
</template>

<script>
import {defineComponent} from 'vue';

export default defineComponent({
  name: 'CalibrationSetSelect',
  props: {
    label: {
      type: String,
      default: "Reference year",
    },
    hint: {
      type: String,
      default: "New model runs use this year's data, and results are compared to its base case",
    },
    disabled: {
      type: Boolean,
      default: false,
    },
  },
  computed: {
    calibration_sets: function () {
      // list in year order rather than the order the sets were added
      return [...this.$store.getters.current_model_area.calibration_data]
        .sort((a, b) => String(a.years ?? "").localeCompare(String(b.years ?? "")) || a.id - b.id)
        .map(calibration_set => {
          return {
            title: this.$store.getters.calibration_set_label(calibration_set.id),
            value: calibration_set.id,
          };
        });
    },
    selected_calibration_set: {
      get() {
        return this.$store.getters.current_model_area.selected_calibration_set_id;
      },
      set(calibration_set_id) {
        this.$store.dispatch("select_calibration_set", calibration_set_id);
      },
    },
  },
});
</script>

<style lang="stylus">
  .sc_calibration_set_select
    max-width: 22em
</style>
