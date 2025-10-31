<template>
  <div id="app" class="min-h-screen bg-gray-100 py-8">
    <div class="container mx-auto px-4">
      <h1 class="text-3xl font-bold text-center mb-8 text-gray-800">
        Vue Date Picker with Period Comparison
      </h1>
      
  <div class="mb-8 max-w-5xl mx-auto w-full">
        <label class="block text-sm font-medium text-gray-700 mb-2">
          Select Date Range:
        </label>
        <DatePickerComponent 
          v-model:selectedPeriod="selectedPeriod"
          v-model:comparePeriod="comparePeriod"
          :triggerText="triggerText"
          @apply="handleApply"
          @cancel="handleCancel"
        />
      </div>


    </div>
  </div>
</template>

<script>
import { ref, computed } from 'vue'
import { format } from 'date-fns'
import DatePickerComponent from './components/DatePickerComponent.vue'

export default {
  name: 'App',
  components: {
    DatePickerComponent
  },
  setup() {
    const selectedPeriod = ref({
      start: new Date(2025, 9, 25), // October 25, 2025
      end: new Date(2025, 9, 31)    // October 31, 2025
    })
    
    const comparePeriod = ref({
      start: new Date(2025, 9, 4),  // October 4, 2025
      end: new Date(2025, 9, 16)    // October 16, 2025
    })

    const triggerText = computed(() => {
      if (selectedPeriod.value.start && selectedPeriod.value.end) {
        return formatPeriod(selectedPeriod.value)
      }
      return 'Choose date range'
    })

    const formatPeriod = (period) => {
      if (!period.start || !period.end) {
        return 'No period selected'
      }
      return `${format(period.start, 'MMM d, yyyy')} - ${format(period.end, 'MMM d, yyyy')}`
    }

    const handleApply = (periods) => {
      console.log('Applied periods:', periods)
      // Handle the applied periods - could save to store, make API calls, etc.
    }

    const handleCancel = () => {
      console.log('Date picker cancelled')
    }

    return {
      selectedPeriod,
      comparePeriod,
      triggerText,
      formatPeriod,
      handleApply,
      handleCancel
    }
  }
}
</script>

<style>
#app {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
</style>