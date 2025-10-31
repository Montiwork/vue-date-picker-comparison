<template>
  <!-- Always visible header with input fields -->
  <div class="relative w-full">
    <div class="bg-white rounded-lg shadow border border-gray-200 p-6 w-full">
      <div class="flex flex-col gap-4 md:flex-row md:items-center md:justify-between">
        <div class="flex flex-wrap items-center gap-4">
          <div class="flex items-center gap-2">
            <span class="text-sm font-medium text-gray-700 whitespace-nowrap">Choose Period:</span>
            <button 
              @click="handleHeaderClick('main')"
              :class="[
                'flex items-center gap-2 px-3 py-2 border rounded-md transition-all text-sm min-w-[220px] relative',
                editingMode === 'main' 
                  ? 'border-blue-500 bg-blue-50 ring-2 ring-blue-200' 
                  : 'border-gray-300 bg-white hover:border-blue-400 hover:bg-blue-50'
              ]"
            >
              <svg class="w-4 h-4 text-gray-400 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path>
              </svg>
              <span class="truncate">{{ formatDateRange(selectedPeriod.start, selectedPeriod.end) }}</span>
              <div v-if="editingMode === 'main'" class="w-2 h-2 bg-blue-500 rounded-full animate-pulse flex-shrink-0"></div>
              <!-- Arrow indicator when open and editing main -->
              <div 
                v-if="isOpen && editingMode === 'main'" 
                class="absolute -bottom-2 left-1/2 transform -translate-x-1/2 w-0 h-0 border-l-8 border-l-transparent border-r-8 border-r-transparent border-t-8 border-t-blue-500"
              ></div>
            </button>
          </div>
          <div class="flex items-center gap-2">
            <span class="text-sm font-medium text-gray-700 whitespace-nowrap">Compare to:</span>
            <button 
              @click="handleHeaderClick('compare')"
              :class="[
                'flex items-center gap-2 px-3 py-2 border rounded-md transition-all text-sm min-w-[220px] relative',
                editingMode === 'compare' 
                  ? 'border-orange-500 bg-orange-50 ring-2 ring-orange-200' 
                  : 'border-gray-300 bg-white hover:border-orange-400 hover:bg-orange-50'
              ]"
            >
              <svg class="w-4 h-4 text-gray-400 flex-shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"></path>
              </svg>
              <span class="truncate">{{ formatDateRange(comparePeriod.start, comparePeriod.end) }}</span>
              <div v-if="editingMode === 'compare'" class="w-2 h-2 bg-orange-500 rounded-full animate-pulse flex-shrink-0"></div>
              <!-- Arrow indicator when open and editing compare -->
              <div 
                v-if="isOpen && editingMode === 'compare'" 
                class="absolute -bottom-2 left-1/2 transform -translate-x-1/2 w-0 h-0 border-l-8 border-l-transparent border-r-8 border-r-transparent border-t-8 border-t-orange-500"
              ></div>
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Dropdown calendar -->
    <div 
      v-if="isOpen"
      class="absolute top-full left-0 right-0 mt-2 z-50 animate-dropdown"
    >
      <div class="bg-white rounded-lg shadow-xl border border-gray-200 w-full">
        <!-- Main picker content -->
        <div class="flex">
          <!-- Left sidebar with presets -->
          <div class="w-64 bg-gray-50 border-r border-gray-200 p-4">
            <div class="mb-6">
              <h3 class="text-sm font-semibold text-blue-600 mb-3 flex items-center">
                <div class="w-2 h-2 bg-blue-600 rounded-full mr-2"></div>
                YOUR CHOICE:
              </h3>
              <div class="space-y-1">
                <button
                  v-for="preset in presets"
                  :key="preset.label"
                  @click="selectPreset(preset)"
                  :class="[
                    'w-full text-left px-3 py-2 text-sm rounded hover:bg-gray-200 transition-colors',
                    selectedPreset === preset.label ? 'bg-gray-200 font-medium' : ''
                  ]"
                >
                  {{ preset.label }}
                </button>
              </div>
            </div>

            <div>
              <h3 class="text-sm font-semibold text-orange-500 mb-3 flex items-center">
                <div class="w-2 h-2 bg-orange-500 rounded-full mr-2"></div>
                COMPARE TO:
              </h3>
              <div class="space-y-1">
                <button
                  v-for="compareOption in compareOptions"
                  :key="compareOption.label"
                  @click="selectCompareOption(compareOption)"
                  :class="[
                    'w-full text-left px-3 py-2 text-sm rounded hover:bg-gray-200 transition-colors',
                    selectedCompareOption === compareOption.label ? 'bg-gray-200 font-medium' : ''
                  ]"
                >
                  {{ compareOption.label }}
                </button>
              </div>
            </div>
          </div>

          <!-- Calendar area -->
          <div class="flex-1 p-6">
            <div class="flex justify-between items-center mb-6">
              <button @click="previousMonth" class="p-2 hover:bg-gray-100 rounded">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path>
                </svg>
              </button>
              
              <div class="flex space-x-8">
                <h2 class="text-lg font-semibold">{{ formatMonth(currentMonth) }}</h2>
                <h2 class="text-lg font-semibold">{{ formatMonth(nextMonthDate) }}</h2>
              </div>
              
              <button @click="nextMonth" class="p-2 hover:bg-gray-100 rounded">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path>
                </svg>
              </button>
            </div>

            <!-- Dual calendar -->
            <div class="grid grid-cols-2 gap-8">
              <!-- First calendar -->
              <div>
                <div class="grid grid-cols-7 gap-1 mb-2">
                  <div v-for="day in ['Su', 'Mo', 'Tu', 'We', 'Th', 'Fr', 'Sa']" :key="day" 
                       class="text-center text-sm font-medium text-gray-500 py-2">
                    {{ day }}
                  </div>
                </div>
                <div class="grid grid-cols-7 gap-1">
                  <button
                    v-for="date in getCalendarDates(currentMonth)"
                    :key="date.key"
                    @click="selectDate(date)"
                    :disabled="!date.isCurrentMonth"
                    :class="getDateClasses(date)"
                    class="h-10 text-sm rounded transition-colors relative"
                  >
                    {{ date.day }}
                  </button>
                </div>
              </div>

              <!-- Second calendar -->
              <div>
                <div class="grid grid-cols-7 gap-1 mb-2">
                  <div v-for="day in ['Su', 'Mo', 'Tu', 'We', 'Th', 'Fr', 'Sa']" :key="day" 
                       class="text-center text-sm font-medium text-gray-500 py-2">
                    {{ day }}
                  </div>
                </div>
                <div class="grid grid-cols-7 gap-1">
                  <button
                    v-for="date in getCalendarDates(nextMonthDate)"
                    :key="date.key"
                    @click="selectDate(date)"
                    :disabled="!date.isCurrentMonth"
                    :class="getDateClasses(date)"
                    class="h-10 text-sm rounded transition-colors relative"
                  >
                    {{ date.day }}
                  </button>
                </div>
              </div>
            </div>

            <!-- Editing mode switcher -->
            <div class="flex items-center justify-center gap-3 mt-6 pb-4 border-b border-gray-200">
              <span class="text-sm text-gray-500">Editing:</span>
              <button
                @click="setEditingMode('main')"
                :class="[
                  'px-4 py-2 text-sm font-medium rounded-md transition-all border',
                  editingMode === 'main'
                    ? 'border-blue-500 bg-blue-50 ring-2 ring-blue-200 text-gray-900'
                    : 'border-gray-300 bg-white hover:border-blue-400 hover:bg-blue-50 text-gray-400'
                ]"
              >
                <div class="flex items-center gap-2">
                  <div class="w-3 h-3 rounded-sm bg-blue-500"></div>
                  Main Period
                </div>
              </button>
              <button
                @click="setEditingMode('compare')"
                :class="[
                  'px-4 py-2 text-sm font-medium rounded-md transition-all border',
                  editingMode === 'compare'
                    ? 'border-orange-500 bg-orange-50 ring-2 ring-orange-200 text-gray-900'
                    : 'border-gray-300 bg-white hover:border-orange-400 hover:bg-orange-50 text-gray-400'
                ]"
              >
                <div class="flex items-center gap-2">
                  <div class="w-3 h-3 rounded-sm bg-orange-500"></div>
                  Compare Period
                </div>
              </button>
            </div>

            <!-- Action buttons -->
            <div class="flex justify-end space-x-3 mt-6">
              <button 
                @click="cancel"
                class="px-6 py-2 border border-gray-300 text-gray-700 rounded-md hover:bg-gray-50 transition-colors"
              >
                Cancel
              </button>
              <button 
                @click="apply"
                class="px-6 py-2 bg-blue-600 text-white rounded-md hover:bg-blue-700 transition-colors"
              >
                Apply
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Backdrop overlay when calendar is open -->
    <div 
      v-if="isOpen" 
      class="fixed inset-0 bg-black bg-opacity-10 z-40"
      @click="closeCalendar"
    ></div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { format, startOfWeek, endOfWeek, startOfMonth, endOfMonth, addDays, subDays, addMonths, subMonths, isSameDay, isSameMonth, isAfter, isBefore, addWeeks, subWeeks } from 'date-fns'

export default {
  name: 'DatePickerComponent',
  props: {
    selectedPeriod: {
      type: Object,
      default: () => ({ start: null, end: null })
    },
    comparePeriod: {
      type: Object,
      default: () => ({ start: null, end: null })
    },
    triggerText: {
      type: String,
      default: 'Choose date range'
    }
  },
  setup(props, { emit }) {
    const isOpen = ref(false)
    const currentMonth = ref(new Date(2025, 8, 1))
    const nextMonthDate = computed(() => addMonths(currentMonth.value, 1))
    
    const selectedPeriod = ref({ ...props.selectedPeriod })
    const comparePeriod = ref({ ...props.comparePeriod })
    
    const selectedPreset = ref('Custom')
    const selectedCompareOption = ref('Custom')
    const editingMode = ref('main')

    const presets = [
      { label: 'Last 7 Days', days: 7 },
      { label: 'Last Week', type: 'last-week' },
      { label: 'Last 30 Days', days: 30 },
      { label: 'Last Month', type: 'last-month' },
      { label: 'Last 90 Days', days: 90 },
      { label: 'Last 6 Months', months: 6 },
      { label: 'Last Year', days: 365 },
      { label: 'This Week', type: 'this-week' },
      { label: 'This Month', type: 'this-month' },
      { label: 'This Year', type: 'this-year' },
      { label: 'Yesterday', days: 1, offset: 1 },
      { label: 'Custom', type: 'custom' }
    ]

    const compareOptions = [
      { label: 'Prev. Period (match day of week)', type: 'previous-period' },
      { label: 'Prev. Year (match day of week)', type: 'previous-year-match' },
      { label: 'Prev. Period', type: 'previous-period-simple' },
      { label: 'Prev. Year', type: 'previous-year' },
      { label: 'Custom', type: 'custom' }
    ]

    const formatDateRange = (start, end) => {
      if (!start || !end) return 'Select dates'
      
      if (isSameDay(start, end)) {
        return format(start, 'MMM d, yyyy')
      }
      
      if (start.getFullYear() === end.getFullYear()) {
        if (start.getMonth() === end.getMonth()) {
          return `${format(start, 'MMM d')} - ${format(end, 'd, yyyy')}`
        } else {
          return `${format(start, 'MMM d')} - ${format(end, 'MMM d, yyyy')}`
        }
      } else {
        return `${format(start, 'MMM d, yyyy')} - ${format(end, 'MMM d, yyyy')}`
      }
    }

    const formatMonth = (date) => {
      return format(date, 'MMMM yyyy')
    }

    const getCalendarDates = (month) => {
      const start = startOfMonth(month)
      const end = endOfMonth(month)
      const startDate = startOfWeek(start)
      const endDate = endOfWeek(end)
      
      const dates = []
      let current = startDate
      
      while (current <= endDate) {
        dates.push({
          date: new Date(current),
          day: current.getDate(),
          isCurrentMonth: isSameMonth(current, month),
          isToday: isSameDay(current, new Date()),
          key: format(current, 'yyyy-MM-dd')
        })
        current = addDays(current, 1)
      }
      
      return dates
    }

    const isInRange = (date, start, end) => {
      if (!start || !end) return false
      return (isSameDay(date, start) || isSameDay(date, end) || (isAfter(date, start) && isBefore(date, end)))
    }

    const isRangeStart = (date, start) => {
      return start && isSameDay(date, start)
    }

    const isRangeEnd = (date, end) => {
      return end && isSameDay(date, end)
    }

    const getDateClasses = (dateObj) => {
      const { date, isCurrentMonth } = dateObj
      const classes = []

      if (!isCurrentMonth) {
        classes.push('text-gray-300 cursor-not-allowed')
        return classes
      }

      const currentPeriod = editingMode.value === 'main' ? selectedPeriod.value : comparePeriod.value
      const otherPeriod = editingMode.value === 'main' ? comparePeriod.value : selectedPeriod.value

      // Check if date is in the period being edited
      const isInCurrentRange = isInRange(date, currentPeriod.start, currentPeriod.end)
      const isCurrentStart = isRangeStart(date, currentPeriod.start)
      const isCurrentEnd = isRangeEnd(date, currentPeriod.end)

      // Check if date is in the other period
      const isInOtherRange = isInRange(date, otherPeriod.start, otherPeriod.end)
      const isOtherStart = isRangeStart(date, otherPeriod.start)
      const isOtherEnd = isRangeEnd(date, otherPeriod.end)

      if (editingMode.value === 'main') {
        if (isCurrentStart || isCurrentEnd) {
          classes.push('bg-blue-600 text-white')
        } else if (isInCurrentRange) {
          classes.push('bg-blue-100 text-blue-900')
        } else if (isOtherStart || isOtherEnd) {
          classes.push('bg-orange-600 text-white')
        } else if (isInOtherRange) {
          classes.push('bg-orange-100 text-orange-900')
        } else {
          classes.push('hover:bg-gray-100 text-gray-900')
        }
      } else {
        if (isCurrentStart || isCurrentEnd) {
          classes.push('bg-orange-600 text-white')
        } else if (isInCurrentRange) {
          classes.push('bg-orange-100 text-orange-900')
        } else if (isOtherStart || isOtherEnd) {
          classes.push('bg-blue-600 text-white')
        } else if (isInOtherRange) {
          classes.push('bg-blue-100 text-blue-900')
        } else {
          classes.push('hover:bg-gray-100 text-gray-900')
        }
      }

      return classes
    }

    const selectDate = (dateObj) => {
      if (!dateObj.isCurrentMonth) return

      const date = dateObj.date
      const currentPeriod = editingMode.value === 'main' ? selectedPeriod.value : comparePeriod.value

      if (!currentPeriod.start || (currentPeriod.start && currentPeriod.end)) {
        // Start new selection
        if (editingMode.value === 'main') {
          selectedPeriod.value = { start: date, end: null }
        } else {
          comparePeriod.value = { start: date, end: null }
        }
      } else if (currentPeriod.start && !currentPeriod.end) {
        // Complete the range
        if (isBefore(date, currentPeriod.start)) {
          if (editingMode.value === 'main') {
            selectedPeriod.value = { start: date, end: currentPeriod.start }
          } else {
            comparePeriod.value = { start: date, end: currentPeriod.start }
          }
        } else {
          if (editingMode.value === 'main') {
            selectedPeriod.value = { start: currentPeriod.start, end: date }
          } else {
            comparePeriod.value = { start: currentPeriod.start, end: date }
          }
        }
      }

      // When manually selecting main period dates
      if (editingMode.value === 'main') {
        selectedPreset.value = 'Custom'
        
        // Auto-recalculate compare period if a compare preset is selected
        if (selectedCompareOption.value !== 'Custom' && selectedPeriod.value.start && selectedPeriod.value.end) {
          const compareOption = compareOptions.find(opt => opt.label === selectedCompareOption.value)
          if (compareOption) {
            comparePeriod.value = calculateCompareDates(compareOption, selectedPeriod.value)
          }
        }
      } else {
        // When manually selecting compare period dates
        selectedCompareOption.value = 'Custom'
      }
    }

    const calculatePresetDates = (preset) => {
      const today = new Date()
      const yesterday = subDays(today, 1)

      switch (preset.type) {
        case 'last-week':
          const lastWeekStart = startOfWeek(subWeeks(today, 1))
          const lastWeekEnd = endOfWeek(subWeeks(today, 1))
          return { start: lastWeekStart, end: lastWeekEnd }
        
        case 'last-month':
          const lastMonth = subMonths(today, 1)
          return { start: startOfMonth(lastMonth), end: endOfMonth(lastMonth) }
        
        case 'this-week':
          return { start: startOfWeek(today), end: endOfWeek(today) }
        
        case 'this-month':
          return { start: startOfMonth(today), end: endOfMonth(today) }
        
        case 'this-year':
          return { start: new Date(today.getFullYear(), 0, 1), end: new Date(today.getFullYear(), 11, 31) }
        
        default:
          if (preset.days) {
            const offset = preset.offset || 0
            const endDate = subDays(today, offset)
            const startDate = subDays(endDate, preset.days - 1)
            return { start: startDate, end: endDate }
          } else if (preset.months) {
            const startDate = subMonths(today, preset.months)
            return { start: startDate, end: yesterday }
          }
          return { start: today, end: today }
      }
    }

    const calculateCompareDates = (compareOption, mainPeriod) => {
      if (!mainPeriod.start || !mainPeriod.end) return { start: null, end: null }

      const daysDiff = Math.abs((mainPeriod.end - mainPeriod.start) / (1000 * 60 * 60 * 24))

      switch (compareOption.type) {
        case 'previous-period':
          // Match day of week logic
          // Find a previous period of same length that starts on the same day of week
          const mainStartDayOfWeek = mainPeriod.start.getDay()
          
          // Start by going back exactly the length of the period + 1 day from main period start
          // This ensures we end before the main period starts
          let compareStart = subDays(mainPeriod.start, daysDiff + 1)
          
          // Now adjust compareStart forward to match the same day of week as mainPeriod.start
          const compareStartDayOfWeek = compareStart.getDay()
          
          if (compareStartDayOfWeek !== mainStartDayOfWeek) {
            // Calculate how many days to go FORWARD to get to the same day of week
            let daysToAdjust = mainStartDayOfWeek - compareStartDayOfWeek
            if (daysToAdjust < 0) {
              daysToAdjust += 7
            }
            compareStart = addDays(compareStart, daysToAdjust)
          }
          
          // Calculate end based on start + period length
          const compareEnd = addDays(compareStart, daysDiff)
          
          return { start: compareStart, end: compareEnd }
        
        case 'previous-period-simple':
          // Simple previous period - just subtract the exact number of days
          const simplePeriodStart = subDays(mainPeriod.start, daysDiff + 1)
          const simplePeriodEnd = subDays(mainPeriod.start, 1)
          return { start: simplePeriodStart, end: simplePeriodEnd }
        
        case 'previous-year-match':
          // Previous year with day of week matching
          const yearAgoDate = new Date(mainPeriod.start)
          yearAgoDate.setFullYear(yearAgoDate.getFullYear() - 1)
          
          const targetDayOfWeek = mainPeriod.start.getDay()
          const yearAgoDayOfWeek = yearAgoDate.getDay()
          
          // Adjust to match the same day of week
          const daysDifference = targetDayOfWeek - yearAgoDayOfWeek
          
          if (daysDifference > 0) {
            yearAgoDate.setDate(yearAgoDate.getDate() + daysDifference)
          } else if (daysDifference < 0) {
            yearAgoDate.setDate(yearAgoDate.getDate() + daysDifference)
          }
          
          const yearAgoEnd = new Date(yearAgoDate)
          yearAgoEnd.setDate(yearAgoEnd.getDate() + daysDiff)
          
          return { start: yearAgoDate, end: yearAgoEnd }
        
        case 'previous-year':
          // Simple previous year - exact same dates one year ago
          const prevYearStart = new Date(mainPeriod.start)
          const prevYearEnd = new Date(mainPeriod.end)
          prevYearStart.setFullYear(prevYearStart.getFullYear() - 1)
          prevYearEnd.setFullYear(prevYearEnd.getFullYear() - 1)
          return { start: prevYearStart, end: prevYearEnd }
        
        default:
          return { start: null, end: null }
      }
    }

    const selectPreset = (preset) => {
      selectedPreset.value = preset.label
      const dates = calculatePresetDates(preset)
      selectedPeriod.value = dates

      // Auto-calculate compare period
      if (selectedCompareOption.value !== 'Custom') {
        const compareOption = compareOptions.find(opt => opt.label === selectedCompareOption.value)
        if (compareOption) {
          comparePeriod.value = calculateCompareDates(compareOption, dates)
        }
      }
    }

    const selectCompareOption = (compareOption) => {
      selectedCompareOption.value = compareOption.label
      
      if (compareOption.type === 'custom') {
        editingMode.value = 'compare'
        return
      }

      const compareDates = calculateCompareDates(compareOption, selectedPeriod.value)
      comparePeriod.value = compareDates
    }

    const setEditingMode = (mode) => {
      editingMode.value = mode
      if (mode === 'main') {
        selectedPreset.value = 'Custom'
      } else {
        selectedCompareOption.value = 'Custom'
      }
    }

    const openCalendar = () => {
      isOpen.value = true
    }

    const closeCalendar = () => {
      isOpen.value = false
    }

    const handleHeaderClick = (mode) => {
      if (editingMode.value === mode && isOpen.value) {
        closeCalendar()
        return
      }

      setEditingMode(mode)
      openCalendar()
    }

    const previousMonth = () => {
      currentMonth.value = subMonths(currentMonth.value, 1)
    }

    const nextMonth = () => {
      currentMonth.value = addMonths(currentMonth.value, 1)
    }

    const apply = () => {
      emit('update:selectedPeriod', selectedPeriod.value)
      emit('update:comparePeriod', comparePeriod.value)
      emit('apply', { 
        selectedPeriod: selectedPeriod.value, 
        comparePeriod: comparePeriod.value 
      })
      isOpen.value = false
    }

    const cancel = () => {
      emit('cancel')
      isOpen.value = false
    }

    onMounted(() => {
      selectedPeriod.value = {
        start: new Date(2025, 9, 25),
        end: new Date(2025, 9, 31)
      }
      
      comparePeriod.value = {
        start: new Date(2025, 9, 18),
        end: new Date(2025, 9, 24)
      }
    })

    return {
      isOpen,
      currentMonth,
      nextMonthDate,
      selectedPeriod,
      comparePeriod,
      selectedPreset,
      selectedCompareOption,
      editingMode,
      presets,
      compareOptions,
      triggerText: computed(() => {
        if (selectedPeriod.value.start && selectedPeriod.value.end) {
          return formatDateRange(selectedPeriod.value.start, selectedPeriod.value.end)
        }
        return props.triggerText
      }),
      formatDateRange,
      formatMonth,
      getCalendarDates,
      getDateClasses,
      selectDate,
      selectPreset,
      selectCompareOption,
      setEditingMode,
  handleHeaderClick,
      previousMonth,
      nextMonth,
      closeCalendar,
      apply,
      cancel
    }
  }
}
</script>

<style scoped>
.animate-dropdown {
  animation: dropdownFadeIn 0.2s ease-out;
}

@keyframes dropdownFadeIn {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>