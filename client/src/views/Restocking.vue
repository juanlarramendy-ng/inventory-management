<template>
  <div class="restocking">

    <!-- Success banner -->
    <div v-if="submittedOrder" class="success-banner">
      <div class="success-banner-content">
        <div class="success-text">
          <strong>Order {{ submittedOrder.order_number }} submitted</strong>
          — estimated delivery in {{ submittedOrder.lead_time_days }} days
          (by {{ formatDate(submittedOrder.expected_delivery) }}).
          <router-link to="/orders" class="banner-link">View in Orders tab</router-link>
        </div>
        <button class="btn-secondary" @click="resetOrder">Place Another Order</button>
      </div>
    </div>

    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Set your budget and get AI-powered restock recommendations based on demand forecasts.</p>
    </div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <template v-else>

      <!-- Budget card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Available Budget</h3>
          <span class="budget-value">{{ budgetFormatted }}</span>
        </div>
        <div class="slider-wrapper">
          <div class="slider-labels">
            <span>$1,000</span>
            <span>$100,000</span>
          </div>
          <input
            v-model.number="budget"
            type="range"
            min="1000"
            max="100000"
            step="1000"
            class="budget-slider"
          />
        </div>
      </div>

      <!-- Recommendations card -->
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Restock Items</h3>
        </div>

        <div v-if="recommendations.length === 0" class="empty-state">
          No demand forecast data available to generate recommendations.
        </div>
        <div v-else>
          <div class="table-container">
            <table>
              <thead>
                <tr>
                  <th>SKU</th>
                  <th>Item Name</th>
                  <th>Trend</th>
                  <th>Current Demand</th>
                  <th>Forecasted</th>
                  <th>% Change</th>
                  <th>Unit Cost</th>
                  <th>Qty</th>
                  <th>Line Total</th>
                </tr>
              </thead>
              <tbody>
                <!-- Within-budget rows -->
                <tr
                  v-for="item in withinBudgetItems"
                  :key="item.id"
                >
                  <td><strong>{{ item.item_sku }}</strong></td>
                  <td>{{ item.item_name }}</td>
                  <td>
                    <span :class="['badge', item.trend]">{{ item.trend }}</span>
                  </td>
                  <td>{{ item.current_demand }}</td>
                  <td><strong>{{ item.forecasted_demand }}</strong></td>
                  <td>
                    <span :class="item.pctGrowth >= 0 ? 'change-positive' : 'change-negative'">
                      {{ item.pctGrowth >= 0 ? '+' : '' }}{{ item.pctGrowth }}%
                    </span>
                  </td>
                  <td>{{ formatCurrency(item.unit_cost) }}</td>
                  <td>{{ item.quantity }}</td>
                  <td><strong>{{ formatCurrency(item.line_total) }}</strong></td>
                </tr>

                <!-- Over-budget divider + rows -->
                <template v-if="overBudgetItems.length > 0">
                  <tr class="over-budget-divider">
                    <td colspan="9">Over budget — items below exceed remaining budget</td>
                  </tr>
                  <tr
                    v-for="item in overBudgetItems"
                    :key="item.id"
                    class="over-budget-row"
                  >
                    <td><strong>{{ item.item_sku }}</strong></td>
                    <td>{{ item.item_name }}</td>
                    <td>
                      <span :class="['badge', item.trend]">{{ item.trend }}</span>
                    </td>
                    <td>{{ item.current_demand }}</td>
                    <td><strong>{{ item.forecasted_demand }}</strong></td>
                    <td>
                      <span :class="item.pctGrowth >= 0 ? 'change-positive' : 'change-negative'">
                        {{ item.pctGrowth >= 0 ? '+' : '' }}{{ item.pctGrowth }}%
                      </span>
                    </td>
                    <td>{{ formatCurrency(item.unit_cost) }}</td>
                    <td>—</td>
                    <td>—</td>
                  </tr>
                </template>
              </tbody>
            </table>
          </div>

          <!-- Summary bar -->
          <div class="summary-bar">
            <div class="summary-stats">
              <span class="summary-item">
                <span class="summary-label">Items</span>
                <span class="summary-value">{{ withinBudgetItems.length }}</span>
              </span>
              <span class="summary-sep">·</span>
              <span class="summary-item">
                <span class="summary-label">Total</span>
                <span class="summary-value">{{ formatCurrency(totalCost) }}</span>
              </span>
              <span class="summary-sep">·</span>
              <span class="summary-item">
                <span class="summary-label">Estimated delivery</span>
                <span class="summary-value">{{ leadTimeDays }} days</span>
              </span>
            </div>
            <button
              class="btn-primary"
              :disabled="withinBudgetItems.length === 0 || placing"
              :class="{ disabled: withinBudgetItems.length === 0 || placing }"
              @click="placeOrder"
            >
              {{ placing ? 'Placing Order...' : 'Place Order' }}
            </button>
          </div>
        </div>
      </div>

    </template>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

export default {
  name: 'Restocking',
  setup() {
    const { currentCurrency } = useI18n()

    // State
    const budget = ref(25000)
    const allForecasts = ref([])
    const allInventory = ref([])
    const loading = ref(true)
    const error = ref(null)
    const placing = ref(false)
    const submittedOrder = ref(null)

    // Helpers
    const formatCurrency = (val) => {
      const currency = currentCurrency.value || 'USD'
      return Number(val).toLocaleString('en-US', {
        style: 'currency',
        currency,
        maximumFractionDigits: 0
      })
    }

    const formatDate = (dateStr) => {
      if (!dateStr) return ''
      const d = new Date(dateStr)
      if (isNaN(d.getTime())) return dateStr
      return d.toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' })
    }

    // Computed
    const budgetFormatted = computed(() => formatCurrency(budget.value))

    const recommendations = computed(() => {
      if (allForecasts.value.length === 0 || allInventory.value.length === 0) return []

      // Build sku → unit_cost map
      const costMap = {}
      for (const item of allInventory.value) {
        costMap[item.sku] = item.unit_cost
      }

      // Enrich forecasts with cost + pctGrowth, skip items with no cost info
      const enriched = []
      for (const forecast of allForecasts.value) {
        const unit_cost = costMap[forecast.item_sku]
        if (unit_cost === undefined) continue
        const pctGrowth = Math.round(
          (forecast.forecasted_demand - forecast.current_demand) / forecast.current_demand * 100
        )
        enriched.push({ ...forecast, unit_cost, pctGrowth })
      }

      // Sort descending by pctGrowth
      enriched.sort((a, b) => b.pctGrowth - a.pctGrowth)

      // Greedy budget allocation
      let remainingBudget = budget.value
      const result = []

      for (const item of enriched) {
        const affordableQty = Math.min(
          Math.floor(remainingBudget / item.unit_cost),
          item.forecasted_demand
        )

        if (affordableQty > 0) {
          const line_total = affordableQty * item.unit_cost
          result.push({ ...item, quantity: affordableQty, line_total, within_budget: true })
          remainingBudget -= line_total
        } else {
          result.push({ ...item, quantity: 0, line_total: 0, within_budget: false })
        }
      }

      return result
    })

    const withinBudgetItems = computed(() =>
      recommendations.value.filter(r => r.within_budget)
    )

    const overBudgetItems = computed(() =>
      recommendations.value.filter(r => !r.within_budget)
    )

    const totalCost = computed(() =>
      withinBudgetItems.value.reduce((sum, r) => sum + r.line_total, 0)
    )

    const leadTimeDays = computed(() => {
      const items = withinBudgetItems.value
      if (items.some(r => r.trend === 'increasing')) return 4
      if (items.some(r => r.trend === 'stable')) return 8
      return 14
    })

    // Data loading
    onMounted(async () => {
      try {
        loading.value = true
        const [forecasts, inventory] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory()
        ])
        allForecasts.value = forecasts
        allInventory.value = inventory
      } catch (err) {
        error.value = 'Failed to load data'
        console.error(err)
      } finally {
        loading.value = false
      }
    })

    // Place order
    const placeOrder = async () => {
      placing.value = true
      try {
        const items = withinBudgetItems.value
        const payload = {
          items: items.map(r => ({
            sku: r.item_sku,
            name: r.item_name,
            quantity: r.quantity,
            unit_cost: r.unit_cost
          })),
          total_cost: items.reduce((sum, r) => sum + r.line_total, 0),
          lead_time_days: leadTimeDays.value
        }
        submittedOrder.value = await api.submitRestockingOrder(payload)
      } catch (err) {
        error.value = 'Failed to submit order'
        console.error(err)
      } finally {
        placing.value = false
      }
    }

    const resetOrder = () => {
      submittedOrder.value = null
      budget.value = 25000
    }

    return {
      budget,
      loading,
      error,
      placing,
      submittedOrder,
      budgetFormatted,
      recommendations,
      withinBudgetItems,
      overBudgetItems,
      totalCost,
      leadTimeDays,
      formatCurrency,
      formatDate,
      placeOrder,
      resetOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  display: flex;
  flex-direction: column;
}

/* Success banner */
.success-banner {
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  border-radius: 8px;
  padding: 1rem 1.25rem;
  margin-bottom: 1.25rem;
}

.success-banner-content {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  flex-wrap: wrap;
}

.success-text {
  font-size: 0.938rem;
  color: #065f46;
  line-height: 1.5;
}

.banner-link {
  color: #059669;
  font-weight: 600;
  text-decoration: underline;
  margin-left: 0.5rem;
}

.banner-link:hover {
  color: #047857;
}

/* Budget slider */
.budget-value {
  font-size: 1.5rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.slider-wrapper {
  padding: 0.5rem 0 0.25rem;
}

.slider-labels {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  color: #94a3b8;
  margin-bottom: 0.5rem;
}

.budget-slider {
  width: 100%;
  accent-color: #2563eb;
  height: 6px;
  cursor: pointer;
}

/* Change indicators */
.change-positive {
  color: #059669;
  font-weight: 600;
  font-size: 0.875rem;
}

.change-negative {
  color: #dc2626;
  font-weight: 600;
  font-size: 0.875rem;
}

/* Over-budget divider row */
.over-budget-divider td {
  background: #f8fafc;
  color: #94a3b8;
  font-size: 0.813rem;
  font-style: italic;
  text-align: center;
  padding: 0.625rem 0.75rem;
  border-top: 2px dashed #e2e8f0;
}

.over-budget-row {
  opacity: 0.4;
}

/* Summary bar */
.summary-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem 0 0;
  margin-top: 0.75rem;
  border-top: 1px solid #e2e8f0;
  flex-wrap: wrap;
  gap: 1rem;
}

.summary-stats {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.summary-sep {
  color: #cbd5e1;
  font-weight: 700;
}

.summary-item {
  display: flex;
  align-items: baseline;
  gap: 0.375rem;
}

.summary-label {
  font-size: 0.813rem;
  color: #64748b;
  font-weight: 500;
}

.summary-value {
  font-size: 0.938rem;
  font-weight: 700;
  color: #0f172a;
}

/* Buttons */
.btn-primary {
  background: #2563eb;
  color: white;
  padding: 0.625rem 1.5rem;
  border-radius: 8px;
  font-weight: 600;
  border: none;
  cursor: pointer;
  font-size: 0.938rem;
  transition: background 0.15s ease;
  white-space: nowrap;
}

.btn-primary:hover:not(.disabled) {
  background: #1d4ed8;
}

.btn-primary.disabled,
.btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-secondary {
  background: white;
  color: #0f172a;
  padding: 0.5rem 1.125rem;
  border-radius: 8px;
  font-weight: 600;
  border: 1px solid #cbd5e1;
  cursor: pointer;
  font-size: 0.875rem;
  transition: background 0.15s ease;
  white-space: nowrap;
}

.btn-secondary:hover {
  background: #f1f5f9;
}

/* Empty state */
.empty-state {
  padding: 3rem;
  text-align: center;
  color: #64748b;
  font-size: 0.938rem;
}
</style>
