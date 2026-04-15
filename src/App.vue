<template>
  <div class="app-container">
    <h1>⭐Склад косметики⭐</h1>
    
    <!-- КАТЕГОРИИ -->
    <section class="section">
      <h2>🌸 Категории</h2>
      <ul>
        <li v-for="cat in categories" :key="cat.id">
          <span class="item-id">#{{ cat.id }}</span>
          <strong>{{ cat.name }}</strong> - {{ cat.description }}
          <div class="item-actions">
            <button class="edit-btn" @click="editCategory(cat)">✏️</button>
            <button class="delete-btn" @click="deleteCategory(cat.id)">🗑️</button>
          </div>
        </li>
      </ul>
      <div class="form-row">
        <input v-model="newCategory.name" placeholder="Название категории" />
        <input v-model="newCategory.description" placeholder="Описание" />
        <button class="add-btn" @click="addCategory">➕ Добавить</button>
      </div>
    </section>

    <!-- СРЕДСТВА -->
    <section class="section">
      <h2>✨ Средства</h2>
      <ul>
        <li v-for="prod in productsWithCategory" :key="prod.id">
          <span class="item-id">#{{ prod.id }}</span>
          <strong>{{ prod.name }}</strong> ({{ prod.brand }}) - {{ prod.categoryName }}
          <div class="item-actions">
            <button class="edit-btn" @click="editProduct(prod)">✏️</button>
            <button class="delete-btn" @click="deleteProduct(prod.id)">🗑️</button>
          </div>
        </li>
      </ul>
      <div class="form-row">
        <input v-model="newProduct.name" placeholder="Название средства" />
        <input v-model="newProduct.brand" placeholder="Бренд" />
        <select v-model="newProduct.categoryId">
          <option :value="null">Выберите категорию</option>
          <option v-for="cat in categories" :value="cat.id">{{ cat.name }}</option>
        </select>
        <input type="date" v-model="newProduct.expirationDate" placeholder="Срок годности" />
        <button class="add-btn" @click="addProduct">➕ Добавить</button>
      </div>
    </section>

    <!-- МЕСТА ХРАНЕНИЯ -->
    <section class="section">
      <h2>🗄️ Места хранения</h2>
      <ul>
        <li v-for="loc in storagesWithProduct" :key="loc.id">
          <span class="item-id">#{{ loc.id }}</span>
          <strong>{{ loc.name }}</strong> - {{ loc.productName }} 
          <span class="quantity-badge">{{ loc.quantity }} шт.</span>
          <span class="expiry-badge" v-if="loc.expirationDate">📅 до {{ loc.expirationDate }}</span>
          <div class="item-actions">
            <button class="edit-btn" @click="editStorage(loc)">✏️</button>
            <button class="delete-btn" @click="deleteStorage(loc.id)">🗑️</button>
          </div>
        </li>
      </ul>
      <div class="form-row">
        <input v-model="newStorage.name" placeholder="Место хранения" />
        <select v-model="newStorage.productId">
          <option :value="null">Выберите средство</option>
          <option v-for="prod in products" :value="prod.id">{{ prod.name }} ({{ prod.brand }})</option>
        </select>
        <input type="number" v-model="newStorage.quantity" placeholder="Кол-во" />
        <input type="date" v-model="newStorage.expirationDate" placeholder="Срок годности" />
        <button class="add-btn" @click="addStorage">➕ Добавить</button>
      </div>
    </section>

    <!-- СТАТИСТИКА -->
    <div class="stats" v-if="storageLocations.length > 0">
      <p>📊 Всего на складе: {{ totalQuantity }} шт.</p>
      <p>📦 Категорий: {{ categories.length }} | Средств: {{ products.length }} | Мест: {{ storageLocations.length }}</p>
    </div>
    <div class="stats empty" v-else>
      <p>📭 На складе пока нет товаров</p>
    </div>

    <button class="reset-btn" @click="resetAll">🔄 Сбросить все данные</button>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue'

// КАТЕГОРИИ
const categories = ref([
  { id: 1, name: 'Уход за лицом', description: 'Кремы, сыворотки, тонеры, маски, пилинги' },
  { id: 2, name: 'Уход за телом', description: 'Лосьоны, скрабы, масла, молочко, антицеллюлитные средства' },
  { id: 3, name: 'Уход за волосами', description: 'Шампуни, кондиционеры, маски, спреи, сыворотки' },
  { id: 4, name: 'Декоративная косметика (лицо)', description: 'Тональные основы, пудры, румяна, хайлайтеры, корректоры' },
  { id: 5, name: 'Макияж глаз', description: 'Тени, подводки, туши, карандаши для глаз' },
  { id: 6, name: 'Макияж губ', description: 'Помады, блески, тинты, карандаши для губ' },
  { id: 7, name: 'Средства для умывания и демакияжа', description: 'Гели, пенки, мицеллярная вода, гидрофильные масла' },
  { id: 8, name: 'Солнцезащита', description: 'Кремы, спреи, стики с SPF' },
  { id: 9, name: 'Наборы', description: 'Готовые наборы' },
])

// СРЕДСТВА
const products = ref([
  { id: 1, name: 'Сыворотка для лица', brand: 'MIXIT', categoryId: 1, expirationDate: '2026-01-15' },
  { id: 2, name: 'Крем для лица с витамином C', brand: 'The Act', categoryId: 1, expirationDate: '2027-02-22' },
  { id: 3, name: 'Дневной крем для лица', brand: 'Чёрный жемчуг', categoryId: 1, expirationDate: '2028-03-10' },
  { id: 4, name: 'Скраб для тела антицеллюлитный сахарный тонизирующий', brand: 'Miss Organic', categoryId: 2, expirationDate: '2026-04-05' },
  { id: 5, name: 'Молочко для тела с соком вишни и миндальным молочком', brand: 'Дав', categoryId: 2, expirationDate: '2027-05-18' },
  { id: 6, name: 'Шампунь для волос укрепляющий SOS Восстановление 250мл', brand: 'Garnier', categoryId: 3, expirationDate: '2028-06-12' },
  { id: 7, name: 'Маска для волос с кератином восстанавливающая', brand: 'VOIS', categoryId: 3, expirationDate: '2026-07-25' },
  { id: 8, name: 'Бальзам для волос Fructis', brand: 'Garnier', categoryId: 3, expirationDate: '2027-08-30' },
  { id: 9, name: 'Тональный крем', brand: 'Love Generation', categoryId: 4, expirationDate: '2028-09-14' },
  { id: 10, name: 'Консилер для лица и глаз Retouche 02', brand: 'VIVIENNE SABO', categoryId: 4, expirationDate: '2026-10-02' },
  { id: 11, name: 'Пудра для лица матирующая Mattriarcat, тон 02 бежевый', brand: 'VIVIENNE SABO', categoryId: 4, expirationDate: '2027-11-19' },
  { id: 12, name: 'Хайлайтер для лица и тела с блеском', brand: 'INFLUENCE BEAUTY', categoryId: 4, expirationDate: '2028-12-03' },
  { id: 13, name: 'Тушь для ресниц коричневый объем Cabaret Premiere', brand: 'VIVIENNE SABO', categoryId: 5, expirationDate: '2026-01-11' },
  { id: 14, name: 'Палетка теней для глаз Dior Backstage', brand: 'Dior', categoryId: 5, expirationDate: '2027-02-27' },
  { id: 15, name: 'Помада для губ стойкая нюд RICH NUDE тон 05', brand: 'STELLARY', categoryId: 6, expirationDate: '2028-03-15' },
  { id: 16, name: 'Масло блеск для губ увлажняющий увеличивающий 01 Make up', brand: 'MIXIT', categoryId: 6, expirationDate: '2026-04-20' },
  { id: 17, name: 'Карандаш для губ нюдовый JOLIES LEVRES тон 103, 1,4 г', brand: 'VIVIENNE SABO', categoryId: 6, expirationDate: '2027-05-01' },
  { id: 18, name: 'Мицеллярная вода NIVEA CARING для лица, глаз и губ сухой и чувствительной кожи, 400 мл', brand: 'NIVEA', categoryId: 7, expirationDate: '2028-06-09' },
  { id: 19, name: 'Пенка для умывания лица с щеточкой 160 мл', brand: 'HOLLY POLLY', categoryId: 7, expirationDate: '2026-07-17' },
  { id: 20, name: 'Солнцезащитный стик для лица спф 50', brand: 'MIXIT', categoryId: 8, expirationDate: '2027-08-24' },
  { id: 21, name: 'Солнцезащитный крем спф для лица увлажняющий SPF50', brand: 'VOIS', categoryId: 8, expirationDate: '2028-09-13' },
  { id: 22, name: 'Набор блеск для губ Rhode 4 шт', brand: 'Rhode', categoryId: 9, expirationDate: '2026-10-02' },
  { id: 23, name: 'Набор Гель для душа и Лосьон для тела Dark Cherry & Almond', brand: 'Sokolov', categoryId: 9, expirationDate: '2027-11-11' },
  { id: 24, name: 'Набор скрабов для тела кокос и грейпфрут', brand: 'The Act', categoryId: 9, expirationDate: '2028-12-29' },
])

// МЕСТА ХРАНЕНИЯ
const storageLocations = ref([
  { id: 1, name: 'Стеллаж А, полка 1', productId: 1, quantity: 5, expirationDate: '2026-01-15' },
  { id: 2, name: 'Стеллаж А, полка 1', productId: 2, quantity: 3, expirationDate: '2027-02-22' },
  { id: 3, name: 'Стеллаж А, полка 1', productId: 3, quantity: 4, expirationDate: '2028-03-10' },
  { id: 4, name: 'Стеллаж А, полка 2', productId: 4, quantity: 2, expirationDate: '2026-04-05' },
  { id: 5, name: 'Стеллаж А, полка 2', productId: 5, quantity: 6, expirationDate: '2027-05-18' },
  { id: 6, name: 'Стеллаж Б, полка 1', productId: 6, quantity: 8, expirationDate: '2028-06-12' },
  { id: 7, name: 'Стеллаж Б, полка 1', productId: 7, quantity: 4, expirationDate: '2026-07-25' },
  { id: 8, name: 'Стеллаж Б, полка 1', productId: 8, quantity: 7, expirationDate: '2027-08-30' },
  { id: 9, name: 'Стеллаж Б, полка 2', productId: 9, quantity: 3, expirationDate: '2028-09-14' },
  { id: 10, name: 'Стеллаж Б, полка 2', productId: 10, quantity: 5, expirationDate: '2026-10-02' },
  { id: 11, name: 'Стеллаж Б, полка 2', productId: 11, quantity: 2, expirationDate: '2027-11-19' },
  { id: 12, name: 'Стеллаж Б, полка 2', productId: 12, quantity: 4, expirationDate: '2028-12-03' },
  { id: 13, name: 'Стеллаж В, полка 1', productId: 13, quantity: 6, expirationDate: '2026-01-11' },
  { id: 14, name: 'Стеллаж В, полка 1', productId: 14, quantity: 2, expirationDate: '2027-02-27' },
  { id: 15, name: 'Стеллаж В, полка 2', productId: 15, quantity: 4, expirationDate: '2028-03-15' },
  { id: 16, name: 'Стеллаж В, полка 2', productId: 16, quantity: 5, expirationDate: '2026-04-20' },
  { id: 17, name: 'Стеллаж В, полка 2', productId: 17, quantity: 3, expirationDate: '2027-05-01' },
  { id: 18, name: 'Стеллаж Г, полка 1', productId: 18, quantity: 10, expirationDate: '2028-06-09' },
  { id: 19, name: 'Стеллаж Г, полка 1', productId: 19, quantity: 4, expirationDate: '2026-07-17' },
  { id: 20, name: 'Холодильная витрина 1', productId: 20, quantity: 3, expirationDate: '2027-08-24' },
  { id: 21, name: 'Холодильная витрина 1', productId: 21, quantity: 2, expirationDate: '2028-09-13' },
  { id: 22, name: 'Стеллаж Д, полка 3', productId: 22, quantity: 3, expirationDate: '2026-10-02' },
  { id: 23, name: 'Стеллаж Д, полка 3', productId: 23, quantity: 2, expirationDate: '2027-11-11' },
  { id: 24, name: 'Стеллаж Д, полка 3', productId: 24, quantity: 4, expirationDate: '2028-12-29' },
])

// Формы
const newCategory = ref({ name: '', description: '' })
const newProduct = ref({ name: '', brand: '', categoryId: null, expirationDate: '' })
const newStorage = ref({ name: '', productId: null, quantity: 1, expirationDate: '' })

const productsWithCategory = computed(() => {
  return products.value.map(prod => ({
    ...prod,
    categoryName: categories.value.find(c => c.id === prod.categoryId)?.name || 'Без категории'
  }))
})

const storagesWithProduct = computed(() => {
  return storageLocations.value.map(loc => {
    const product = products.value.find(p => p.id === loc.productId)
    return {
      ...loc,
      productName: product ? `${product.name} (${product.brand})` : 'Неизвестно'
    }
  })
})

const totalQuantity = computed(() => {
  return storageLocations.value.reduce((sum, loc) => sum + loc.quantity, 0)
})

// Категории
const addCategory = () => {
  if (!newCategory.value.name) return
  categories.value.push({
    id: Date.now(),
    name: newCategory.value.name,
    description: newCategory.value.description,
  })
  newCategory.value = { name: '', description: '' }
}

const deleteCategory = (id) => {
  if (confirm('Удалить категорию?')) {
    categories.value = categories.value.filter(c => c.id !== id)
  }
}

const editCategory = (cat) => {
  const newName = prompt('Новое название категории:', cat.name)
  if (newName) cat.name = newName
  const newDesc = prompt('Новое описание:', cat.description)
  if (newDesc !== null) cat.description = newDesc
}

// Средства
const addProduct = () => {
  if (!newProduct.value.name) return
  products.value.push({
    id: Date.now(),
    name: newProduct.value.name,
    brand: newProduct.value.brand,
    categoryId: newProduct.value.categoryId,
    expirationDate: newProduct.value.expirationDate,
  })
  newProduct.value = { name: '', brand: '', categoryId: null, expirationDate: '' }
}

const deleteProduct = (id) => {
  if (confirm('Удалить средство?')) {
    products.value = products.value.filter(p => p.id !== id)
    storageLocations.value = storageLocations.value.filter(loc => loc.productId !== id)
  }
}

const editProduct = (prod) => {
  const newName = prompt('Новое название средства:', prod.name)
  if (newName) prod.name = newName
  const newBrand = prompt('Новый бренд:', prod.brand)
  if (newBrand !== null) prod.brand = newBrand
}

// Места хранения
const addStorage = () => {
  if (!newStorage.value.name || !newStorage.value.productId) return
  storageLocations.value.push({
    id: Date.now(),
    name: newStorage.value.name,
    productId: newStorage.value.productId,
    quantity: newStorage.value.quantity,
    expirationDate: newStorage.value.expirationDate,
  })
  newStorage.value = { name: '', productId: null, quantity: 1, expirationDate: '' }
}

const deleteStorage = (id) => {
  storageLocations.value = storageLocations.value.filter(loc => loc.id !== id)
}

const editStorage = (loc) => {
  const newName = prompt('Новое название места:', loc.name)
  if (newName) loc.name = newName
  const newQty = prompt('Новое количество:', String(loc.quantity))
  if (newQty && !isNaN(newQty)) loc.quantity = parseInt(newQty)
}

const resetAll = () => {
  if (confirm('Сбросить все данные?')) {
    location.reload()
  }
}

const saveToLocalStorage = () => {
  localStorage.setItem('cosmetics_categories', JSON.stringify(categories.value))
  localStorage.setItem('cosmetics_products', JSON.stringify(products.value))
  localStorage.setItem('cosmetics_storage', JSON.stringify(storageLocations.value))
}

const loadFromLocalStorage = () => {
  const savedCategories = localStorage.getItem('cosmetics_categories')
  if (savedCategories) categories.value = JSON.parse(savedCategories)
  const savedProducts = localStorage.getItem('cosmetics_products')
  if (savedProducts) products.value = JSON.parse(savedProducts)
  const savedStorage = localStorage.getItem('cosmetics_storage')
  if (savedStorage) storageLocations.value = JSON.parse(savedStorage)
}

watch([categories, products, storageLocations], () => {
  saveToLocalStorage()
}, { deep: true })

onMounted(() => {
  loadFromLocalStorage()
})
</script>

<style scoped>
/* ПАСТЕЛЬНЫЕ ТОНА */
.app-container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
  background: #fef9f5;
  min-height: 100vh;
}

h1 {
  text-align: center;
  color: #d4969b;
  font-size: 2rem;
  margin-bottom: 30px;
  font-weight: 400;
  letter-spacing: 1px;
}

/* СЕКЦИИ */
.section {
  background: #ffffff;
  border-radius: 20px;
  padding: 20px;
  margin-bottom: 24px;
  border: 1px solid #f0e4dc;
}

.section-header {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 20px;
  border-bottom: 1px solid #f3e1d9;
  padding-bottom: 10px;
}

.section-icon {
  font-size: 1.3rem;
}

h2 {
  margin: 0;
  color: #b89a8b;
  font-size: 1.2rem;
  font-weight: 500;
}

/* СПИСОК — ТЕПЕРЬ ВСЁ РОВНО */
.items-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.item-card {
  display: grid;
  grid-template-columns: 50px 1fr 100px;
  align-items: center;
  background: #fefaf8;
  padding: 10px 15px;
  border-radius: 12px;
  border: 1px solid #f5e6df;
  gap: 12px;
}

/* Для категорий (3 колонки) */
.item-card.category {
  grid-template-columns: 50px 180px 1fr 100px;
}

/* Для средств (4 колонки) */
.item-card.product {
  grid-template-columns: 50px 200px 130px 1fr 100px;
}

/* Для мест хранения (5 колонок) */
.item-card.storage {
  grid-template-columns: 50px 160px 200px 70px 100px 100px;
}

.item-id {
  background: #f3e1d9;
  color: #b16e62;
  padding: 4px 8px;
  border-radius: 16px;
  font-size: 0.7rem;
  font-weight: 600;
  text-align: center;
  width: 30px;
  display: inline-block;
}

.item-name {
  font-weight: 500;
  color: #5c4b43;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.item-brand {
  color: #a8897a;
  font-size: 0.85rem;
}

.item-category {
  background: #f5ede8;
  padding: 3px 10px;
  border-radius: 20px;
  font-size: 0.7rem;
  color: #b16e62;
  width: fit-content;
}

.item-desc {
  color: #a8897a;
  font-size: 0.8rem;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.item-product {
  color: #5c4b43;
  font-size: 0.85rem;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.quantity {
  background: #e8f0e7;
  color: #7faa7a;
  padding: 3px 10px;
  border-radius: 20px;
  font-size: 0.75rem;
  font-weight: 500;
  text-align: center;
}

.expiry {
  background: #fef3db;
  color: #d4a373;
  padding: 3px 10px;
  border-radius: 20px;
  font-size: 0.7rem;
  white-space: nowrap;
}

.item-actions {
  display: flex;
  gap: 6px;
  justify-content: flex-end;
}

/* КНОПКИ */
button {
  background: transparent;
  border: none;
  border-radius: 30px;
  padding: 6px 12px;
  cursor: pointer;
  transition: all 0.2s ease;
  font-size: 0.8rem;
}

.edit-btn {
  background: #f5ede8;
  color: #c09b8a;
}

.edit-btn:hover {
  background: #e8d9d1;
}

.delete-btn {
  background: #fef0ec;
  color: #dba594;
}

.delete-btn:hover {
  background: #fce4db;
  color: #c97a62;
}

.add-btn {
  background: #e8d9d1;
  color: #8b6b5e;
  padding: 8px 20px;
}

.add-btn:hover {
  background: #deccc1;
}

.reset-btn {
  background: #f5e6df;
  color: #b89a8b;
  border: none;
  padding: 12px 24px;
  font-size: 0.9rem;
  border-radius: 30px;
  width: 100%;
  margin-top: 20px;
  font-weight: 500;
}

.reset-btn:hover {
  background: #eedcd3;
}

/* ФОРМЫ */
.form-row {
  display: flex;
  gap: 10px;
  margin-top: 20px;
  flex-wrap: wrap;
  align-items: center;
}

input, select {
  padding: 8px 14px;
  border: 1px solid #eedcd3;
  border-radius: 30px;
  font-size: 0.85rem;
  background: white;
  font-family: inherit;
}

input:focus, select:focus {
  outline: none;
  border-color: #dbb8aa;
  box-shadow: 0 0 0 2px rgba(219, 184, 170, 0.2);
}

/* СТАТИСТИКА */
.stats {
  background: #fbf3ef;
  padding: 20px;
  border-radius: 20px;
  text-align: center;
  margin-bottom: 20px;
  border: 1px solid #f5e4db;
  display: flex;
  justify-content: center;
  gap: 40px;
  flex-wrap: wrap;
}

.stat-card {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.stat-value {
  font-size: 1.8rem;
  font-weight: 500;
  color: #d4969b;
}

.stat-label {
  font-size: 0.75rem;
  color: #b89a8b;
  margin-top: 4px;
}

.stats.empty p {
  color: #cfb6a8;
  margin: 0;
}

/* АДАПТИВНОСТЬ */
@media (max-width: 900px) {
  .item-card {
    grid-template-columns: 40px 1fr 80px !important;
    gap: 8px;
  }
  
  .item-id {
    width: 25px;
    font-size: 0.65rem;
  }
  
  .item-name, .item-desc, .item-product {
    white-space: normal;
  }
  
  .stats {
    gap: 20px;
  }
  
  .stat-value {
    font-size: 1.3rem;
  }
}
</style>