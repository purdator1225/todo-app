# Todo List App 📝

A simple, full-stack todo list application built with Express and React.

## Features

- ✅ Add new todos
- ✅ Mark todos as complete
- ✅ Delete todos
- ✅ Clean, modern UI
- ✅ REST API backend

## Tech Stack

**Backend:**
- Express.js
- Node.js
- CORS enabled

**Frontend:**
- React 18
- Hooks (useState, useEffect)
- Fetch API

## Getting Started

### Backend

```bash
cd backend
npm install
npm start
```

Server runs on `http://localhost:5000`

### Frontend

```bash
cd frontend
npm install
npm start
```

App runs on `http://localhost:3000`

## API Endpoints

- `GET /api/todos` - Get all todos
- `POST /api/todos` - Create a new todo
- `PUT /api/todos/:id` - Update a todo (toggle completion)
- `DELETE /api/todos/:id` - Delete a todo

## Future Enhancements

- [ ] Persist data to database (MongoDB/PostgreSQL)
- [ ] Add todo editing functionality
- [ ] Add filtering (all/active/completed)
- [ ] Add due dates
- [ ] Add categories/tags
- [ ] User authentication

## License

MIT
