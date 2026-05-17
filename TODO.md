# SQL Database Setup for SSTYLEMART - Progress Tracker

## Overall Goal
Migrate backend to PostgreSQL + Sequelize. Add deps, config, models, routes, controllers, seed data.

## Steps (Strike through when done)

### Phase 1: Dependencies & Config
- [ ] Update `package.json` with backend deps/scripts
- [ ] Install deps (`npm install`)
- [ ] Create `.env.example` with placeholders

### Phase 2: Database & Models
- [x] Refactor `backend/config/database.js` (Sequelize PostgreSQL)
- [x] Update models: `User.js`, `Product.js`, `Order.js` to Sequelize
- [ ] Test connection


### Phase 3: Routes & Controllers
- [x] Create missing routes: `authRoutes.js`, `productRoutes.js`, `orderRoutes.js`
- [x] Refactor `authController.js`; create `productController.js`, `orderController.js`
- [x] Update `server.js`


### Phase 4: Seed & Test
- [x] Create `backend/seed.js`
- [ ] Run seed, test APIs


### Phase 5: Frontend Integration (Optional)
- [ ] Add API calls in React components

**Current Step: 1 - Update package.json**
