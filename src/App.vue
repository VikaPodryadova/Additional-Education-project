<template>
  <div class="app-container">
    <h1 class="title-with-stars">
      ⭐ Склад косметики ⭐
      <div class="stars-over-title">
        <span v-for="star in stars" :key="star.id" class="star" :style="star.style">⭐</span>
      </div>
    </h1>

    <div class="search-wrapper">
      <input 
        v-model="searchInput" 
        @keyup.enter="performSearch" 
        type="text" 
        placeholder="Поиск средств "
        class="search-input"
      />
      <button v-if="searchInput" class="clear-search" @click="clearSearch">✖</button>
      <button class="search-btn" @click="performSearch">🔍 Найти</button>
    </div>

    <section class="section">
      <h2>🌸 Категории</h2>
      <ul>
        <li v-for="cat in categories" :key="cat.id">
          <span class="item-id">#{{ cat.id }}</span>
          <span class="category-icon">{{ getCategoryIcon(cat.id) }}</span>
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

    <section class="section">
      <h2>✨ Средства</h2>
      <div v-if="filteredProducts.length === 0 && searchQuery" class="no-results">
        🔍 Ничего не найдено для "{{ searchQuery }}"
      </div>
      <ul v-else>
        <li v-for="prod in filteredProducts" :key="prod.id">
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

    <section class="section">
      <h2>🗄️ Места хранения</h2>
      <ul>
        <li v-for="loc in storagesWithProduct" :key="loc.id">
          <span class="item-id">#{{ loc.id }}</span>
          <strong>{{ loc.name }}</strong> - {{ loc.productName }} 
          <span class="quantity-badge">{{ loc.quantity }} шт.</span>
          <span class="expiry-badge" v-if="loc.expirationDate" :class="{ expired: isExpired(loc.expirationDate) }">
            📅 до {{ loc.expirationDate }}
          </span>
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

    <div class="stats" v-if="storageLocations.length > 0">
      <p>📊 Всего на складе: {{ totalQuantity }} шт.</p>
      <p>📦 Категорий: {{ categories.length }} | Средств: {{ products.length }} | Мест: {{ storageLocations.length }}</p>
      <p v-if="soonExpiringCount > 0" class="warning-text">⚠️ Заканчивается (менее 10 шт): {{ soonExpiringCount }} позиций</p>
    </div>
    <div class="stats empty" v-else>
      <p>📭 На складе пока нет товаров</p>
    </div>

    <button class="reset-btn" @click="resetAll">🔄 Сбросить все данные</button>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, watch } from 'vue'

const stars = ref([])

const createStars = () => {
  const starCount = 30
  for (let i = 0; i < starCount; i++) {
    stars.value.push({
      id: i,
      style: {
        left: Math.random() * 100 + '%',
        top: Math.random() * 100 + '%',
        animationDuration: 2 + Math.random() * 4 + 's',
        animationDelay: Math.random() * 3 + 's',
        fontSize: (10 + Math.random() * 16) + 'px',
        opacity: 0.4 + Math.random() * 0.6
      }
    })
  }
}

const searchInput = ref('')
const searchQuery = ref('')

const performSearch = () => {
  searchQuery.value = searchInput.value
}

const clearSearch = () => {
  searchInput.value = ''
  searchQuery.value = ''
}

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

const filteredProducts = computed(() => {
  if (!searchQuery.value) return productsWithCategory.value
  const query = searchQuery.value.toLowerCase().trim()
  return productsWithCategory.value.filter(prod => 
    prod.name.toLowerCase().includes(query) || 
    prod.brand.toLowerCase().includes(query)
  )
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

const soonExpiringCount = computed(() => {
  return storageLocations.value.filter(loc => loc.quantity < 10).length
})

const isExpired = (date) => {
  return new Date(date) < new Date()
}

const getCategoryIcon = (id) => {
  const icons = {
    1: '🧴', 2: '🧼', 3: '🫧', 4: '💄', 5: '👁️',
    6: '💋', 7: '💧', 8: '☀️', 9: '🎁'
  }
  return icons[id] || '✨'
}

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
  createStars()
})
</script>

<style scoped>
.app-container {
  position: relative;
  max-width: 1400px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Segoe UI', system-ui, sans-serif;
  background: linear-gradient(135deg, #ffe8e0 0%, #ffd4c8 100%);
  min-height: 100vh;
}

.title-with-stars {
  position: relative;
  text-align: center;
  color: #e86f6f;
  font-size: 2.5rem;
  margin-bottom: 30px;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
  display: inline-block;
  width: 100%;
}

.stars-over-title {
  position: absolute;
  top: -30px;
  left: 0;
  width: 100%;
  height: 80px;
  pointer-events: none;
  z-index: 10;
  overflow: visible;
}

.star {
  position: absolute;
  animation: floatStar linear infinite;
  user-select: none;
  text-shadow: 0 0 3px gold;
}

@keyframes floatStar {
  0% {
    transform: translateY(0) rotate(0deg);
    opacity: 0;
  }
  20% {
    opacity: 1;
  }
  80% {
    opacity: 1;
  }
  100% {
    transform: translateY(-60px) rotate(360deg);
    opacity: 0;
  }
}

.search-wrapper {
  display: flex;
  gap: 10px;
  margin-bottom: 25px;
  align-items: center;
  flex-wrap: wrap;
}

.search-input {
  flex: 1;
  padding: 14px 20px;
  border: 2px solid #ffb89a;
  border-radius: 60px;
  font-size: 1rem;
  background: white;
  transition: all 0.3s;
}

.search-input:focus {
  outline: none;
  border-color: #e86f6f;
  box-shadow: 0 0 0 3px rgba(232, 111, 111, 0.2);
}

.search-btn {
  background: #e86f6f;
  color: white;
  border: none;
  border-radius: 60px;
  padding: 14px 28px;
  cursor: pointer;
  font-size: 1rem;
  transition: all 0.2s;
}

.search-btn:hover {
  background: #e05858;
  transform: scale(1.02);
}

.clear-search {
  background: #ffe0d5;
  border: none;
  border-radius: 60px;
  padding: 14px 20px;
  cursor: pointer;
  color: #e86f6f;
  font-size: 1rem;
}

.section {
  background: white;
  border-radius: 20px;
  padding: 20px;
  margin-bottom: 24px;
  border: 1px solid #ffb89a;
  box-shadow: 0 4px 12px rgba(0,0,0,0.08);
}

h2 {
  color: #e86f6f;
  margin: 0 0 16px 0;
  font-size: 1.3rem;
  padding-bottom: 8px;
  border-bottom: 2px solid #ffe0d5;
}

ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

li {
  background: #fffaf8;
  border: 1px solid #ffcdb5;
  border-radius: 14px;
  padding: 12px 16px;
  margin-bottom: 10px;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 10px;
  transition: all 0.2s;
}

li:hover {
  transform: translateX(5px);
  border-color: #e86f6f;
  box-shadow: 0 2px 8px rgba(232, 111, 111, 0.15);
}

.item-id {
  background: #ffe0d5;
  color: #e86f6f;
  padding: 3px 10px;
  border-radius: 20px;
  font-size: 0.7rem;
  font-weight: 700;
}

.category-icon {
  font-size: 1.3rem;
  min-width: 32px;
  text-align: center;
}

.quantity-badge {
  background: #e8f5e8;
  color: #6fbf6f;
  padding: 3px 10px;
  border-radius: 20px;
  font-size: 0.7rem;
  font-weight: 600;
}

.expiry-badge {
  background: #fff0e0;
  color: #e89f6f;
  padding: 3px 10px;
  border-radius: 20px;
  font-size: 0.7rem;
}

.expired {
  background: #ffe0e0;
  color: #e86f6f;
  text-decoration: line-through;
}

.item-actions {
  display: inline-flex;
  gap: 5px;
  margin-left: auto;
}

button {
  background: transparent;
  border: none;
  border-radius: 30px;
  padding: 5px 12px;
  cursor: pointer;
  font-size: 0.8rem;
  transition: all 0.2s;
}

.edit-btn {
  background: #f0e6e0;
  color: #e89f6f;
}

.delete-btn {
  background: #ffe0e0;
  color: #e86f6f;
}

.add-btn {
  background: #e86f6f;
  color: white;
  padding: 8px 20px;
}

.reset-btn {
  background: #ffe0d5;
  color: #e86f6f;
  border: none;
  padding: 12px 24px;
  font-size: 1rem;
  border-radius: 30px;
  width: 100%;
  margin-top: 20px;
  cursor: pointer;
  font-weight: 600;
}

button:hover {
  transform: scale(1.02);
  opacity: 0.9;
}

.form-row {
  display: flex;
  gap: 10px;
  margin-top: 20px;
  flex-wrap: wrap;
  align-items: center;
}

input, select {
  padding: 8px 14px;
  border: 1px solid #ffcdb5;
  border-radius: 30px;
  font-size: 0.85rem;
  background: white;
  font-family: inherit;
}

input:focus, select:focus {
  outline: none;
  border-color: #e86f6f;
}

.stats {
  background: white;
  padding: 15px 20px;
  border-radius: 20px;
  text-align: center;
  margin-bottom: 20px;
  border: 1px solid #ffb89a;
}

.stats p {
  margin: 5px 0;
  color: #b8866f;
}

.warning-text {
  color: #e86f6f;
  font-weight: bold;
}

.stats.empty p {
  color: #cfb6a8;
}

.no-results {
  text-align: center;
  padding: 30px;
  background: white;
  border-radius: 20px;
  color: #e86f6f;
  font-weight: 500;
}
@media (max-width: 700px) {
  li {
    flex-direction: column;
    align-items: flex-start;
  }
  
  .item-actions {
    margin-left: 0;
    align-self: flex-end;
  }
  
  .form-row {
    flex-direction: column;
  }
  
  input, select, .add-btn {
    width: 100%;
  }
  
  .search-wrapper {
    flex-direction: column;
  }
  
  .search-btn, .clear-search {
    width: 100%;
  }
}
</style>