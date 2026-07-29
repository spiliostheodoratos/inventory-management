<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Set a budget to get demand-driven restock recommendations</p>
    </div>

    <div v-if="loading" class="loading">Loading...</div>
    <div v-else-if="error && !orderPlaced" class="error">{{ error }}</div>

    <template v-if="!loading">
      <!-- Budget Panel -->
      <div class="card budget-card">
        <div class="card-header">
          <h3 class="card-title">Budget: {{ formatCurrency(budget) }}</h3>
        </div>
        <div class="budget-controls">
          <input
            type="range"
            class="budget-slider"
            :min="500"
            :max="150000"
            :step="500"
            v-model.number="budget"
          />
          <input
            type="number"
            class="budget-input"
            :min="500"
            :max="500000"
            v-model.number="budget"
          />
        </div>
        <div class="budget-stats">
          <div class="budget-stat">
            <span class="budget-stat-label">Estimated Order Total</span>
            <span class="budget-stat-value">{{ formatCurrency(orderTotal) }}</span>
          </div>
          <div class="budget-stat">
            <span class="budget-stat-label">Remaining</span>
            <span class="budget-stat-value" :class="{ 'remaining-positive': budget - orderTotal >= 0, 'remaining-negative': budget - orderTotal < 0 }">
              {{ formatCurrency(budget - orderTotal) }}
            </span>
          </div>
        </div>
      </div>

      <!-- Success Confirmation -->
      <div v-if="orderPlaced && orderResult" class="card success-card">
        <div class="success-header">
          <div class="success-icon">&#10003;</div>
          <h3>Order Placed Successfully</h3>
        </div>
        <div class="success-details">
          <div class="success-row">
            <span class="success-label">Order Number</span>
            <span class="success-value"><strong>{{ orderResult.order_number }}</strong></span>
          </div>
          <div class="success-row">
            <span class="success-label">Expected Delivery</span>
            <span class="success-value">{{ formatDate(orderResult.expected_delivery) }}</span>
          </div>
          <div class="success-row">
            <span class="success-label">Total Value</span>
            <span class="success-value"><strong>{{ formatCurrency(orderResult.total_value) }}</strong></span>
          </div>
        </div>
        <div class="success-actions">
          <router-link to="/orders" class="btn btn-secondary">View in Orders</router-link>
          <button class="btn btn-primary" @click="startNewOrder">Start New Order</button>
        </div>
      </div>

      <!-- Recommendations Section -->
      <div v-if="!orderPlaced" class="card">
        <div class="card-header">
          <h3 class="card-title">Recommended Items ({{ recommendedItems.length }})</h3>
        </div>

        <div v-if="recommendedItems.length === 0" class="empty-state">
          <p>No items fit within the current budget.</p>
          <p v-if="isFinite(cheapestItemCost)" class="empty-hint">
            Minimum single-item cost: {{ formatCurrency(cheapestItemCost) }}
          </p>
        </div>

        <div v-else class="table-container">
          <table class="restock-table">
            <thead>
              <tr>
                <th class="col-check"></th>
                <th class="col-sku">SKU</th>
                <th class="col-name">Item Name</th>
                <th class="col-trend">Trend</th>
                <th class="col-qty">Forecasted Qty</th>
                <th class="col-cost">Unit Cost</th>
                <th class="col-total">Total Cost</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendedItems" :key="item.item_sku" :class="{ 'row-selected': selectedSkus.has(item.item_sku) }">
                <td class="col-check">
                  <input
                    type="checkbox"
                    :checked="selectedSkus.has(item.item_sku)"
                    @change="toggleSku(item.item_sku)"
                    class="row-checkbox"
                  />
                </td>
                <td class="col-sku"><strong>{{ item.item_sku }}</strong></td>
                <td class="col-name">{{ item.item_name }}</td>
                <td class="col-trend">
                  <span :class="['badge', trendClass(item.trend)]">{{ item.trend }}</span>
                </td>
                <td class="col-qty">{{ item.forecasted_demand }}</td>
                <td class="col-cost">{{ formatCurrency(item.unit_cost) }}</td>
                <td class="col-total"><strong>{{ formatCurrency(item.total_cost) }}</strong></td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="order-actions">
          <div v-if="error" class="error inline-error">{{ error }}</div>
          <button
            class="btn btn-primary btn-place-order"
            :disabled="selectedItems.length === 0 || placing"
            @click="placeOrder"
          >
            {{ placing ? 'Placing...' : `Place Order (${selectedItems.length} item${selectedItems.length !== 1 ? 's' : ''})` }}
          </button>
        </div>
      </div>
    </template>
  </div>
</template>

<script>
import { ref, computed, watch, onMounted } from 'vue'
import { api } from '../api'

export default {
  name: 'Restocking',
  setup() {
    const budget = ref(25000)
    const loading = ref(true)
    const error = ref(null)
    const forecasts = ref([])
    const skuCostMap = ref({})
    const selectedSkus = ref(new Set())
    const placing = ref(false)
    const orderPlaced = ref(false)
    const orderResult = ref(null)

    const loadData = async () => {
      loading.value = true
      error.value = null
      try {
        const [forecastData, inventoryData] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory(),
        ])
        forecasts.value = forecastData
        skuCostMap.value = Object.fromEntries(inventoryData.map(i => [i.sku, i.unit_cost]))
      } catch (err) {
        error.value = 'Failed to load data'
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const recommendedItems = computed(() => {
      const sorted = [...forecasts.value].sort((a, b) => {
        const order = { increasing: 0, stable: 1, decreasing: 2 }
        return (order[a.trend] ?? 1) - (order[b.trend] ?? 1)
      })

      let remaining = budget.value
      const results = []

      for (const item of sorted) {
        const unitCost = skuCostMap.value[item.item_sku]
        if (unitCost === undefined) continue
        const totalCost = unitCost * item.forecasted_demand
        if (totalCost <= remaining) {
          results.push({ ...item, unit_cost: unitCost, total_cost: totalCost })
          remaining -= totalCost
        }
      }

      return results
    })

    watch(recommendedItems, () => {
      selectedSkus.value = new Set(recommendedItems.value.map(i => i.item_sku))
    }, { immediate: true })

    const selectedItems = computed(() => {
      return recommendedItems.value.filter(i => selectedSkus.value.has(i.item_sku))
    })

    const orderTotal = computed(() => {
      return selectedItems.value.reduce((sum, i) => sum + i.total_cost, 0)
    })

    const cheapestItemCost = computed(() => {
      let min = Infinity
      for (const item of forecasts.value) {
        const unitCost = skuCostMap.value[item.item_sku]
        if (unitCost === undefined) continue
        const totalCost = unitCost * item.forecasted_demand
        if (totalCost < min) min = totalCost
      }
      return min
    })

    const toggleSku = (sku) => {
      const next = new Set(selectedSkus.value)
      if (next.has(sku)) {
        next.delete(sku)
      } else {
        next.add(sku)
      }
      selectedSkus.value = next
    }

    const trendClass = (trend) => {
      if (trend === 'increasing') return 'badge-success'
      if (trend === 'stable') return 'badge-info'
      return 'badge-warning'
    }

    const formatDate = (iso) => {
      const d = new Date(iso)
      if (isNaN(d.getTime())) return iso
      return d.toLocaleDateString('en-US', { year: 'numeric', month: 'short', day: 'numeric' })
    }

    const formatCurrency = (value) => {
      return '$' + Number(value).toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 })
    }

    const placeOrder = async () => {
      if (selectedItems.value.length === 0) {
        error.value = 'Select at least one item before placing an order.'
        return
      }
      placing.value = true
      error.value = null
      try {
        const now = new Date().toISOString()
        const delivery = new Date(Date.now() + 14 * 86400 * 1000).toISOString()
        const payload = {
          customer: 'Internal Restocking',
          items: selectedItems.value.map(i => ({
            sku: i.item_sku,
            name: i.item_name,
            quantity: i.forecasted_demand,
            unit_price: i.unit_cost,
          })),
          status: 'Submitted',
          order_date: now,
          expected_delivery: delivery,
          total_value: orderTotal.value,
          warehouse: null,
          category: null,
        }
        const result = await api.createRestockingOrder(payload)
        orderResult.value = result
        orderPlaced.value = true
        selectedSkus.value = new Set()
      } catch (err) {
        error.value = 'Failed to place order. Please try again.'
        console.error(err)
      } finally {
        placing.value = false
      }
    }

    const startNewOrder = () => {
      orderPlaced.value = false
      orderResult.value = null
      error.value = null
      loadData()
    }

    onMounted(loadData)

    return {
      budget,
      loading,
      error,
      forecasts,
      selectedSkus,
      placing,
      orderPlaced,
      orderResult,
      recommendedItems,
      selectedItems,
      orderTotal,
      cheapestItemCost,
      toggleSku,
      trendClass,
      formatDate,
      formatCurrency,
      placeOrder,
      startNewOrder,
    }
  }
}
</script>

<style scoped>
.restocking {
  padding: 0;
}

.budget-card {
  margin-bottom: 1.25rem;
}

.budget-controls {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.25rem;
}

.budget-slider {
  flex: 1;
  height: 6px;
  accent-color: #2563eb;
  cursor: pointer;
}

.budget-input {
  width: 140px;
  padding: 0.5rem 0.75rem;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  font-size: 0.875rem;
  color: #0f172a;
  background: #fff;
}

.budget-input:focus {
  outline: none;
  border-color: #2563eb;
  box-shadow: 0 0 0 2px rgba(37, 99, 235, 0.15);
}

.budget-stats {
  display: flex;
  gap: 2rem;
}

.budget-stat {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.budget-stat-label {
  font-size: 0.75rem;
  font-weight: 600;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.budget-stat-value {
  font-size: 1.25rem;
  font-weight: 700;
  color: #0f172a;
}

.remaining-positive {
  color: #059669;
}

.remaining-negative {
  color: #dc2626;
}

.restock-table {
  width: 100%;
  table-layout: fixed;
}

.col-check {
  width: 44px;
}

.col-sku {
  width: 110px;
}

.col-name {
  width: auto;
}

.col-trend {
  width: 110px;
}

.col-qty {
  width: 120px;
}

.col-cost {
  width: 110px;
}

.col-total {
  width: 120px;
}

.row-checkbox {
  width: 16px;
  height: 16px;
  cursor: pointer;
  accent-color: #2563eb;
}

.row-selected {
  background: #eff6ff;
}

.badge {
  display: inline-block;
  padding: 0.25rem 0.625rem;
  border-radius: 999px;
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: capitalize;
  letter-spacing: 0.02em;
}

.badge-success {
  background: #d1fae5;
  color: #065f46;
}

.badge-info {
  background: #dbeafe;
  color: #1e40af;
}

.badge-warning {
  background: #fef3c7;
  color: #92400e;
}

.badge-submitted {
  background: #7c3aed;
  color: #fff;
}

.empty-state {
  padding: 2.5rem;
  text-align: center;
  color: #64748b;
  font-size: 0.938rem;
}

.empty-hint {
  margin-top: 0.5rem;
  font-size: 0.813rem;
  color: #94a3b8;
}

.order-actions {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 1rem;
  padding-top: 1rem;
  border-top: 1px solid #e2e8f0;
  margin-top: 1rem;
}

.inline-error {
  margin: 0;
  padding: 0.5rem 0.875rem;
  font-size: 0.813rem;
}

.btn {
  padding: 0.625rem 1.25rem;
  border-radius: 6px;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  border: none;
  transition: all 0.15s ease;
  text-decoration: none;
  display: inline-flex;
  align-items: center;
}

.btn-primary {
  background: #2563eb;
  color: #fff;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-primary:disabled {
  background: #93c5fd;
  cursor: not-allowed;
}

.btn-secondary {
  background: #f1f5f9;
  color: #334155;
  border: 1px solid #e2e8f0;
}

.btn-secondary:hover {
  background: #e2e8f0;
}

.btn-place-order {
  min-width: 200px;
  justify-content: center;
}

.success-card {
  border-left: 4px solid #059669;
  background: #f0fdf4;
  border-color: #a7f3d0;
}

.success-header {
  display: flex;
  align-items: center;
  gap: 0.875rem;
  margin-bottom: 1.25rem;
}

.success-icon {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: #d1fae5;
  color: #065f46;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.25rem;
  font-weight: 700;
  flex-shrink: 0;
}

.success-header h3 {
  font-size: 1.125rem;
  font-weight: 700;
  color: #065f46;
}

.success-details {
  display: flex;
  flex-direction: column;
  gap: 0.625rem;
  margin-bottom: 1.25rem;
  padding: 1rem;
  background: #fff;
  border-radius: 6px;
  border: 1px solid #a7f3d0;
}

.success-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.875rem;
}

.success-label {
  color: #64748b;
  font-weight: 500;
}

.success-value {
  color: #0f172a;
}

.success-actions {
  display: flex;
  gap: 0.75rem;
  align-items: center;
}
</style>
