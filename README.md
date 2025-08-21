# Catch-the-{
  "name": "catch-the-drops",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.0.0",
    "autoprefixer": "^10.4.14",
    "postcss": "^8.4.23",
    "tailwindcss": "^3.3.2",
    "vite": "^4.4.0"
  }
}drop
Catch the drop 
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  build: {
    outDir: "dist"
  }
});
{
  "name": "Catch the Drops",
  "short_name": "Drops",
  "start_url": ".",
  "display": "standalone",
  "background_color": "#000000",
  "theme_color": "#1d4ed8",
  "orientation": "portrait",
  "icons": [
    {
      "src": "icons/icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    },
    {
      "src": "icons/icon-512.png",
      "sizes": "512x512",
      "type": "image/png"
    }
  ]
}self.addEventListener("install", (event) => {
  event.waitUntil(
    caches.open("drops-cache").then((cache) => {
      return cache.addAll(["/", "/index.html"]);
    })
  );
});

self.addEventListener("fetch", (event) => {
  event.respondWith(
    caches.match(event.request).then((response) => {
      return response || fetch(event.request);
    })
  );
});
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";
import "./index.css";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
import React, { useState, useEffect } from "react";

export default function App() {
  const [playerX, setPlayerX] = useState(200);
  const [dropY, setDropY] = useState(0);
  const [dropX, setDropX] = useState(Math.random() * 360);
  const [score, setScore] = useState(0);
  const [gameOver, setGameOver] = useState(false);

  useEffect(() => {
    if (gameOver) return;

    const interval = setInterval(() => {
      setDropY((y) => {
        if (y > 480) {
          if (dropX > playerX && dropX < playerX + 80) {
            setScore((s) => s + 1);
            resetDrop();
          } else {
            setGameOver(true);
          }
        }
        return y + 5;
      });
    }, 50);

    return () => clearInterval(interval);
  }, [dropX, playerX, gameOver]);

  const resetDrop = () => {
    setDropY(0);
    setDropX(Math.random() * 360);
  };

  const moveLeft = () => setPlayerX((x) => Math.max(0, x - 20));
  const moveRight = () => setPlayerX((x) => Math.min(360, x + 20));

  return (
    <div className="flex flex-col items-center justify-center h-screen bg-gradient-to-b from-blue-900 to-black text-white">
      <h1 className="text-3xl font-bold mb-2">Catch the Drops</h1>
      <p className="mb-2">Score: {score}</p>

      <div className="relative w-[400px] h-[500px] bg-gray-800 rounded-lg overflow-hidden">
        {/* Drop */}
        <div
          className="absolute w-6 h-6 bg-blue-400 rounded-full"
          style={{ top: dropY, left: dropX }}
        />

        {/* Player */}
        <div
          className="absolute h-4 w-20 bg-green-500 bottom-2"
          style={{ left: playerX }}
        />

        {/* Game Over */}
        {gameOver && (
          <div className="absolute inset-0 flex items-center justify-center bg-black bg-opacity-80">
            <div className="text-center">
              <h2 className="text-2xl mb-2">Game Over</h2>
              <p className="mb-2">Final Score: {score}</p>
              <button
                className="px-4 py-2 bg-blue-600 rounded"
                onClick={() => {
                  setScore(0);
                  setGameOver(false);
                  resetDrop();
                }}
              >
                Restart
              </button>
            </div>
          </div>
        )}
      </div>

      {/* Controls */}
      <div className="mt-4 flex gap-4">
        <button onClick={moveLeft} className="px-4 py-2 bg-blue-600 rounded">
          ⬅ Left
        </button>
        <button onClick={moveRight} className="px-4 py-2 bg-blue-600 rounded">
          Right ➡
        </button>
      </div>
    </div>
  );
}

@tailwind base;
@tailwind components;
@tailwind utilities;

body {
  margin: 0;
  font-family: sans-serif;
}
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Privacy Policy - Catch the Drops</title>
</head>
<body>
  <h1>Privacy Policy</h1>
  <p>Catch the Drops does not collect, store, or share any personal information.</p>
</body>
</html>
# Catch the Drops 🎮

**Short Description (max 80 chars):**  
Catch falling drops and score points in this fun arcade game!

**Full Description:**  
Catch the Drops is a simple yet addictive arcade-style game. Move your paddle to catch falling drops and score as many points as possible. Miss a drop and the game is over! Challenge yourself and try to beat your high score.

- Easy one-touch controls  
- Smooth gameplay  
- Works offline as a PWA  
- Fun for all ages  

Privacy Policy: [link to your hosted privacy-policy.html]
