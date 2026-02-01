Perpus API
const express = require('express');
const jwt = require('jsonwebtoken');

const app = express();
app.use(express.json());

const SECRET_KEY = 'perpus_rahasia';

// data dummy
let users = [
  { id: 1, username: 'admin', password: '123' }
];

// LOGIN
app.post('/login', (req, res) => {
  const { username, password } = req.body;

  const user = users.find(
    u => u.username === username && u.password === password
  );

  if (!user) {
    return res.status(401).json({ message: 'Login gagal' });
  }

  const token = jwt.sign(
    { id: user.id, username: user.username },
    SECRET_KEY,
    { expiresIn: '1h' }
  );

  res.json({ message: 'Login berhasil', token });
});

// MIDDLEWARE JWT
function verifyToken(req, res, next) {
  const authHeader = req.headers['authorization'];
  if (!authHeader) {
    return res.status(403).json({ message: 'Token tidak ada' });
  }

  const token = authHeader.split(' ')[1];
  jwt.verify(token, SECRET_KEY, (err, decoded) => {
    if (err) {
      return res.status(401).json({ message: 'Token tidak valid' });
    }
    req.user = decoded;
    next();
  });
}

// GET USERS (PROTECTED)
app.get('/users', verifyToken, (req, res) => {
  res.json({ users });
});

app.listen(3000, () => {
  console.log('Server jalan di http://localhost:3000');
});

