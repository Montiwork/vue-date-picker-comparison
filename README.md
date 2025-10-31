# Vue Date Picker with Period Comparison

A sophisticated Vue 3 date picker component that allows users to select date periods and compare them with previous periods, similar to analytics dashboards.

## 🎯 **User Experience Best Practices**

### Clear Visual Feedback
- **Blue highlighting** indicates you're editing the main period
- **Orange highlighting** indicates you're editing the comparison period
- **Pulsing dots** show which period is currently being edited
- **"Editing:" indicator** clearly shows the current mode

### Intuitive Interaction Flow
1. **Click on period fields** to switch between main/compare editing modes
2. **Preset buttons** automatically set both periods intelligently
3. **Custom selection** gives full manual control
4. **Auto-switching** back to main mode after completing compare selection

### Smart Defaults
- **Comparison periods** are always placed BEFORE the main period
- **Period length matching** ensures fair comparisons
- **Automatic calculation** of previous periods

## Features

- **Period Selection**: Choose start and end dates for your main period
- **Period Comparison**: Select a comparison period to analyze against
- **Clear Mode Switching**: Visual indicators show which period you're editing
- **Preset Options**: Quick selection with presets like "Last 7 Days", "Last Week", "Last 30 Days", etc.
- **Dual Calendar View**: Navigate through months with side-by-side calendar display
- **Modern UI**: Clean, responsive design with Tailwind CSS
- **Date Utilities**: Built with date-fns for robust date handling

## Quick Start

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start development server:**
   ```bash
   npm run dev
   ```

3. **Open your browser:**
   Navigate to `http://localhost:5174/`

## Usage

### Basic Implementation

```vue
<template>
  <DatePickerComponent 
    v-model:selectedPeriod="selectedPeriod"
    v-model:comparePeriod="comparePeriod"
    @apply="handleApply"
    @cancel="handleCancel"
  />
</template>

<script>
import DatePickerComponent from './components/DatePickerComponent.vue'

export default {
  components: {
    DatePickerComponent
  },
  setup() {
    const selectedPeriod = ref({
      start: new Date(2025, 9, 25),
      end: new Date(2025, 9, 31)
    })
    
    const comparePeriod = ref({
      start: new Date(2025, 9, 4),
      end: new Date(2025, 9, 16)
    })

    const handleApply = (periods) => {
      console.log('Applied periods:', periods)
    }

    const handleCancel = () => {
      console.log('Cancelled')
    }

    return {
      selectedPeriod,
      comparePeriod,
      handleApply,
      handleCancel
    }
  }
}
</script>
```

## Component Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `selectedPeriod` | Object | `{ start: null, end: null }` | The main selected date period |
| `comparePeriod` | Object | `{ start: null, end: null }` | The comparison date period |

## Events

| Event | Payload | Description |
|-------|---------|-------------|
| `apply` | `{ selectedPeriod, comparePeriod }` | Emitted when user clicks Apply |
| `cancel` | - | Emitted when user clicks Cancel |
| `update:selectedPeriod` | Period object | Updates the selected period |
| `update:comparePeriod` | Period object | Updates the comparison period |

## Preset Options

The component includes several preset options for quick period selection:

- **Last 7 Days**: Previous 7 days from today
- **Last Week**: Previous complete week
- **Last 30 Days**: Previous 30 days from today
- **Last Month**: Previous complete month
- **Last 90 Days**: Previous 90 days from today
- **Custom**: Manual date selection

## Comparison Options

Multiple comparison period options are available:

- **Prev. Period (match day of week)**: Previous period with matching weekdays
- **Prev. Year (match day of week)**: Same period from previous year with matching weekdays
- **Prev. Period**: Simple previous period
- **Prev. Year**: Same period from previous year
- **Custom**: Manual comparison period selection

## Technologies Used

- **Vue 3**: Composition API for reactive components
- **Vite**: Fast build tool and development server
- **Tailwind CSS**: Utility-first CSS framework
- **date-fns**: Modern JavaScript date utility library

## Customization

The component is built with Tailwind CSS and can be easily customized by modifying the CSS classes in the component template. The color scheme uses:

- **Primary (Blue)**: Main period selection
- **Secondary (Orange)**: Comparison period selection
- **Gray**: UI elements and navigation

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

MIT License - feel free to use this component in your projects!

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request