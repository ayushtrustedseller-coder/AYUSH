{
  "name": "gaming-id-seller",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev -p 3000",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "prisma:migrate": "prisma migrate dev",
    "prisma:seed": "node prisma/seed.js"
  },
  "dependencies": {
    "next": "13.4.7",
    "react": "18.2.0",
    "react-dom": "18.2.0",
    "tailwindcss": "^3.3.2",
    "prisma": "^4.16.0",
    "@prisma/client": "^4.16.0",
    "next-auth": "^4.22.1",
    "stripe": "^12.0.0",
    "axios": "^1.4.0",
    "cloudinary": "^1.30.0"
  },
  "devDependencies": {
    "eslint": "8.0.0"
  }
}
