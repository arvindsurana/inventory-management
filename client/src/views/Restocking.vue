<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking</h2>
      <p>Optimize inventory replenishment based on demand forecasts</p>
    </div>

    <!-- Budget Control Card -->
    <div class="card budget-card">
      <div class="card-header">
        <h3 class="card-title">Restocking Budget</h3>
        <span class="budget-display">{{ currencySymbol }}{{ formatNumber(budget) }}</span>
      </div>
      <div class="budget-controls">
        <span class="budget-label">{{ currencySymbol }}1,000</span>
        <input
          type="range"
          class="budget-slider"
          min="1000"
          max="50000"
          step="500"
          v-model.number="budget"
          @input="onBudgetChange"
        />
        <span class="budget-label">{{ currencySymbol }}50,000</span>
        <input
          type="number"
          class="budget-input"
          min="1000"
          max="50000"
          step="500"
          v-model.number="budgetInputValue"
          @change="onBudgetInputChange"
          @keydown.enter="onBudgetInputChange"
        />
      </div>
    </div>

    <!-- Success Banner -->
    <div v-if="orderConfirmation" class="success-banner">
      <div class="success-icon">
        <svg width="20" height="20" viewBox="0 0 20 20" fill="none">
          <circle cx="10" cy="10" r="10" fill="#059669"/>
          <path d="M6 10l3 3 5-5" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </div>
      <div class="success-content">
        <strong>Order Submitted Successfully</strong>
        <span>Order #{{ orderConfirmation.order_number }} confirmed — estimated lead time: {{ orderConfirmation.lead_time_days }} days</span>
      </div>
      <button class="banner-close" @click="orderConfirmation = null">
        <svg width="16" height="16" viewBox="0 0 16 16" fill="none">
          <path d="M4 4l8 8M12 4l-8 8" stroke="#065f46" stroke-width="2" stroke-linecap="round"/>
        </svg>
      </button>
    </div>

    <!-- Recommendations -->
    <div v-if="loading" class="loading">Loading recommendations...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <!-- Empty state -->
      <div v-if="recommendations.length === 0" class="card empty-state">
        <p>No restocking recommendations for the current budget. Try increasing the budget.</p>
      </div>

      <div v-else class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Items</h3>
          <span class="item-count">{{ recommendations.length }} item{{ recommendations.length !== 1 ? 's' : '' }}</span>
        </div>

        <div class="table-container">
          <table>
            <thead>
              <tr>
                <th>SKU</th>
                <th>Item Name</th>
                <th>Trend</th>
                <th>Demand Gap</th>
                <th>Unit Cost</th>
                <th>Recommended Qty</th>
                <th>Line Total</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendations" :key="item.item_sku">
                <td><strong>{{ item.item_sku }}</strong></td>
                <td>{{ item.item_name }}</td>
                <td>
                  <span :class="['badge', item.trend]">{{ item.trend }}</span>
                </td>
                <td>{{ item.demand_gap }}</td>
                <td>{{ currencySymbol }}{{ item.unit_cost.toFixed(2) }}</td>
                <td><strong>{{ item.recommended_qty }}</strong></td>
                <td>{{ currencySymbol }}{{ formatNumber(item.line_total) }}</td>
              </tr>
            </tbody>
            <tfoot>
              <tr class="totals-row">
                <td colspan="6" class="total-label">Total Cost</td>
                <td class="total-value">{{ currencySymbol }}{{ formatNumber(totalCost) }}</td>
              </tr>
              <tr class="remaining-row">
                <td colspan="6" class="remaining-label">Remaining Budget</td>
                <td :class="['remaining-value', remainingBudget < 0 ? 'over-budget' : 'under-budget']">
                  {{ currencySymbol }}{{ formatNumber(remainingBudget) }}
                </td>
              </tr>
            </tfoot>
          </table>
        </div>

        <div class="card-footer">
          <div class="budget-summary">
            <div class="budget-bar-wrapper">
              <div class="budget-bar">
                <div
                  class="budget-bar-fill"
                  :style="{ width: Math.min((totalCost / budget) * 100, 100) + '%' }"
                  :class="{ 'over-limit': totalCost > budget }"
                ></div>
              </div>
              <span class="budget-percent">{{ ((totalCost / budget) * 100).toFixed(0) }}% of budget used</span>
            </div>
          </div>

          <button
            class="place-order-btn"
            :disabled="recommendations.length === 0 || submitting"
            @click="placeOrder"
          >
            <span v-if="submitting">Submitting Order...</span>
            <span v-else>Place Restocking Order</span>
          </button>
        </div>
      </div>
    </div>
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

    const currencySymbol = computed(() => currentCurrency.value === 'JPY' ? '¥' : '$')

    const budget = ref(10000)
    const budgetInputValue = ref(10000)
    const recommendations = ref([])
    const loading = ref(false)
    const error = ref(null)
    const submitting = ref(false)
    const orderConfirmation = ref(null)

    let debounceTimer = null

    const totalCost = computed(() =>
      recommendations.value.reduce((sum, item) => sum + item.line_total, 0)
    )

    const remainingBudget = computed(() => budget.value - totalCost.value)

    const formatNumber = (value) => {
      return value.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 })
    }

    const loadRecommendations = async () => {
      loading.value = true
      error.value = null
      try {
        const data = await api.getRestockingRecommendations(budget.value)
        recommendations.value = data
      } catch (err) {
        error.value = 'Failed to load restocking recommendations'
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const onBudgetChange = () => {
      budgetInputValue.value = budget.value
      orderConfirmation.value = null
      clearTimeout(debounceTimer)
      debounceTimer = setTimeout(() => {
        loadRecommendations()
      }, 300)
    }

    const onBudgetInputChange = () => {
      let value = Number(budgetInputValue.value)
      if (isNaN(value) || value < 1000) value = 1000
      if (value > 50000) value = 50000
      // Round to nearest 500
      value = Math.round(value / 500) * 500
      budget.value = value
      budgetInputValue.value = value
      orderConfirmation.value = null
      clearTimeout(debounceTimer)
      debounceTimer = setTimeout(() => {
        loadRecommendations()
      }, 300)
    }

    const placeOrder = async () => {
      if (recommendations.value.length === 0 || submitting.value) return
      submitting.value = true
      error.value = null
      try {
        const result = await api.submitRestockingOrder({
          items: recommendations.value,
          total_value: totalCost.value
        })
        orderConfirmation.value = result
        recommendations.value = []
      } catch (err) {
        error.value = 'Failed to submit order. Please try again.'
        console.error(err)
      } finally {
        submitting.value = false
      }
    }

    onMounted(loadRecommendations)

    return {
      currencySymbol,
      budget,
      budgetInputValue,
      recommendations,
      loading,
      error,
      submitting,
      orderConfirmation,
      totalCost,
      remainingBudget,
      formatNumber,
      onBudgetChange,
      onBudgetInputChange,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  padding: 0;
}

/* Budget Card */
.budget-card {
  margin-bottom: 1.25rem;
}

.budget-card .card-header {
  margin-bottom: 1rem;
}

.budget-display {
  font-size: 1.5rem;
  font-weight: 700;
  color: #0d9488;
  letter-spacing: -0.025em;
}

.budget-controls {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.budget-label {
  font-size: 0.813rem;
  font-weight: 600;
  color: #64748b;
  white-space: nowrap;
}

.budget-slider {
  flex: 1;
  height: 6px;
  -webkit-appearance: none;
  appearance: none;
  background: #e2e8f0;
  border-radius: 3px;
  outline: none;
  cursor: pointer;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #0d9488;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 4px rgba(13, 148, 136, 0.4);
  transition: box-shadow 0.2s ease;
}

.budget-slider::-webkit-slider-thumb:hover {
  box-shadow: 0 1px 8px rgba(13, 148, 136, 0.6);
}

.budget-slider::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: #0d9488;
  cursor: pointer;
  border: 2px solid white;
  box-shadow: 0 1px 4px rgba(13, 148, 136, 0.4);
}

.budget-input {
  width: 110px;
  padding: 0.5rem 0.75rem;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  font-size: 0.875rem;
  font-weight: 600;
  color: #0f172a;
  background: #f8fafc;
  outline: none;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.budget-input:focus {
  border-color: #0d9488;
  box-shadow: 0 0 0 3px rgba(13, 148, 136, 0.12);
  background: white;
}

/* Success Banner */
.success-banner {
  display: flex;
  align-items: center;
  gap: 0.875rem;
  background: #d1fae5;
  border: 1px solid #6ee7b7;
  border-radius: 8px;
  padding: 0.875rem 1.25rem;
  margin-bottom: 1.25rem;
}

.success-icon {
  flex-shrink: 0;
  display: flex;
  align-items: center;
}

.success-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 0.125rem;
}

.success-content strong {
  font-size: 0.938rem;
  font-weight: 700;
  color: #065f46;
}

.success-content span {
  font-size: 0.875rem;
  color: #065f46;
}

.banner-close {
  background: none;
  border: none;
  cursor: pointer;
  padding: 0.25rem;
  border-radius: 4px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  transition: background 0.2s ease;
}

.banner-close:hover {
  background: rgba(6, 95, 70, 0.1);
}

/* Item Count */
.item-count {
  font-size: 0.813rem;
  font-weight: 600;
  color: #64748b;
  background: #f1f5f9;
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
}

/* Table Footer */
tfoot tr {
  border-top: 2px solid #e2e8f0;
}

.totals-row td,
.remaining-row td {
  padding: 0.625rem 0.75rem;
  font-size: 0.875rem;
}

.total-label,
.remaining-label {
  text-align: right;
  font-weight: 600;
  color: #475569;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  font-size: 0.75rem;
}

.total-value {
  font-weight: 700;
  font-size: 1rem;
  color: #0f172a;
}

.remaining-value {
  font-weight: 700;
  font-size: 1rem;
}

.remaining-value.under-budget {
  color: #059669;
}

.remaining-value.over-budget {
  color: #dc2626;
}

/* Card Footer */
.card-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-top: 1.25rem;
  border-top: 1px solid #e2e8f0;
  margin-top: 0.25rem;
  gap: 1.5rem;
}

.budget-summary {
  flex: 1;
}

.budget-bar-wrapper {
  display: flex;
  align-items: center;
  gap: 0.875rem;
}

.budget-bar {
  flex: 1;
  height: 8px;
  background: #e2e8f0;
  border-radius: 4px;
  overflow: hidden;
}

.budget-bar-fill {
  height: 100%;
  background: #0d9488;
  border-radius: 4px;
  transition: width 0.3s ease;
}

.budget-bar-fill.over-limit {
  background: #dc2626;
}

.budget-percent {
  font-size: 0.813rem;
  font-weight: 600;
  color: #64748b;
  white-space: nowrap;
}

/* Place Order Button */
.place-order-btn {
  padding: 0.75rem 2rem;
  background: #0d9488;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s ease, box-shadow 0.2s ease, transform 0.1s ease;
  white-space: nowrap;
  flex-shrink: 0;
}

.place-order-btn:hover:not(:disabled) {
  background: #0f766e;
  box-shadow: 0 4px 12px rgba(13, 148, 136, 0.35);
  transform: translateY(-1px);
}

.place-order-btn:active:not(:disabled) {
  transform: translateY(0);
  box-shadow: none;
}

.place-order-btn:disabled {
  background: #94a3b8;
  cursor: not-allowed;
  box-shadow: none;
  transform: none;
}

/* Empty State */
.empty-state {
  text-align: center;
  padding: 3rem;
  color: #64748b;
  font-size: 0.938rem;
}
</style>
