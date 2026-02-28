import React, { useState, useEffect, useRef } from 'react';
import { Zap, Shield, Zap as Lightning, RotateCcw } from 'lucide-react';

export default function RunnerGame() {
  const [gameState, setGameState] = useState('menu'); // menu, playing, gameOver
  const [score, setScore] = useState(0);
  const [highScore, setHighScore] = useState(0);
  const [playerPos, setPlayerPos] = useState(1); // 0, 1, 2 for three lanes
  const [obstacles, setObstacles] = useState([]);
  const [powerUps, setPowerUps] = useState([]);
  const [invincible, setInvincible] = useState(false);
  const [speed, setSpeed] = useState(8);
  const gameLoopRef = useRef(null);
  const obstacleIdRef = useRef(0);
  const powerUpIdRef = useRef(0);
  const invincibleTimerRef = useRef(null);

  // Handle keyboard input
  useEffect(() => {
    const handleKeyPress = (e) => {
      if (gameState !== 'playing') return;
      
      if (e.key === 'ArrowLeft') {
        setPlayerPos(p => Math.max(0, p - 1));
      } else if (e.key === 'ArrowRight') {
        setPlayerPos(p => Math.min(2, p + 1));
      }
    };

    window.addEventListener('keydown', handleKeyPress);
    return () => window.removeEventListener('keydown', handleKeyPress);
  }, [gameState]);

  // Main game loop
  useEffect(() => {
    if (gameState !== 'playing') return;

    gameLoopRef.current = setInterval(() => {
      // Move obstacles
      setObstacles(prev => {
        const updated = prev
          .map(obs => ({ ...obs, y: obs.y + speed }))
          .filter(obs => obs.y < 800);

        // Check collisions
        updated.forEach(obs => {
          if (
            obs.y > 650 && obs.y < 750 &&
            obs.lane === playerPos &&
            !invincible
          ) {
            setGameState('gameOver');
            clearInterval(gameLoopRef.current);
          }
        });

        return updated;
      });

      // Move power-ups
      setPowerUps(prev => {
        const updated = prev
          .map(pup => ({ ...pup, y: pup.y + speed }))
          .filter(pup => pup.y < 800);

        // Check power-up collection
        updated.forEach(pup => {
          if (
            pup.y > 650 && pup.y < 750 &&
            pup.lane === playerPos
          ) {
            if (pup.type === 'shield') {
              setInvincible(true);
              if (invincibleTimerRef.current) clearTimeout(invincibleTimerRef.current);
              invincibleTimerRef.current = setTimeout(() => {
                setInvincible(false);
              }, 5000);
            } else if (pup.type === 'boost') {
              setSpeed(s => Math.min(15, s + 2));
            }
            setScore(s => s + 50);
          }
        });

        return updated;
      });

      // Increment score
      setScore(s => s + 1);

      // Spawn obstacles (less frequently as speed increases)
      if (Math.random() < Math.min(0.03 + speed * 0.005, 0.08)) {
        const lane = Math.floor(Math.random() * 3);
        setObstacles(prev => [...prev, {
          id: obstacleIdRef.current++,
          lane,
          y: -50,
          type: Math.random() < 0.7 ? 'car' : 'cone'
        }]);
      }

      // Spawn power-ups
      if (Math.random() < 0.005) {
        const lane = Math.floor(Math.random() * 3);
        setPowerUps(prev => [...prev, {
          id: powerUpIdRef.current++,
          lane,
          y: -50,
          type: Math.random() < 0.6 ? 'shield' : 'boost'
        }]);
      }
    }, 30);

    return () => clearInterval(gameLoopRef.current);
  }, [gameState, playerPos, speed, invincible]);

  const startGame = () => {
    setGameState('playing');
    setScore(0);
    setPlayerPos(1);
    setObstacles([]);
    setPowerUps([]);
    setInvincible(false);
    setSpeed(8);
    obstacleIdRef.current = 0;
    powerUpIdRef.current = 0;
  };

  const endGame = () => {
    if (score > highScore) {
      setHighScore(score);
    }
    setGameState('gameOver');
  };

  const resetGame = () => {
    setGameState('menu');
  };

  return (
    <div className="relative w-full h-screen overflow-hidden bg-gradient-to-b from-slate-900 via-blue-900 to-slate-950">
      {/* Background city effect */}
      <div className="absolute inset-0 opacity-30">
        <div className="absolute w-32 h-64 bg-gradient-to-r from-blue-400 to-transparent left-0 top-20"></div>
        <div className="absolute w-32 h-64 bg-gradient-to-l from-cyan-400 to-transparent right-0 top-40"></div>
      </div>

      {/* Game arena */}
      <div className="relative w-full h-screen flex items-center justify-center">
        <div className="w-96 h-screen max-h-96 bg-slate-800 rounded-2xl shadow-2xl overflow-hidden border-2 border-cyan-400">
          
          {/* Top UI */}
          <div className="absolute top-0 left-0 right-0 bg-gradient-to-b from-slate-900 to-transparent p-4 z-20 flex justify-between items-center">
            <div className="text-white">
              <div className="text-xs text-cyan-400 font-mono">SCORE</div>
              <div className="text-2xl font-bold text-white">{score}</div>
            </div>
            <div className="text-white text-right">
              <div className="text-xs text-cyan-400 font-mono">BEST</div>
              <div className="text-2xl font-bold text-white">{highScore}</div>
            </div>
            {invincible && (
              <div className="animate-pulse">
                <Shield className="w-6 h-6 text-yellow-400" />
              </div>
            )}
          </div>

          {/* Game board */}
          <div className="w-full h-full bg-gradient-to-b from-slate-700 to-slate-900 relative overflow-hidden">
            
            {/* Road lanes */}
            <div className="absolute inset-0 flex">
              {[0, 1, 2].map(i => (
                <div
                  key={i}
                  className="flex-1 border-r border-cyan-400 border-opacity-20"
                  style={{
                    backgroundImage: `repeating-linear-gradient(
                      0deg,
                      transparent,
                      transparent 20px,
                      rgba(34, 211, 238, 0.1) 20px,
                      rgba(34, 211, 238, 0.1) 25px
                    )`
                  }}
                />
              ))}
            </div>

            {/* Obstacles */}
            {obstacles.map(obs => (
              <div
                key={obs.id}
                className="absolute transition-none"
                style={{
                  left: `${(obs.lane / 3) * 100 + 16}%`,
                  top: `${obs.y}px`,
                  width: '60px',
                  height: '50px'
                }}
              >
                {obs.type === 'car' ? (
                  <div className="w-full h-full bg-gradient-to-r from-red-500 to-red-600 rounded-lg shadow-lg transform -skew-x-6 border-2 border-red-700">
                    <div className="flex h-full">
                      <div className="flex-1 bg-red-700 m-1 rounded-sm opacity-50"></div>
                      <div className="flex-1 bg-red-700 m-1 rounded-sm opacity-50"></div>
                    </div>
                  </div>
                ) : (
                  <div className="w-full h-full bg-gradient-to-b from-orange-400 to-orange-600 rounded-full shadow-lg transform rotate-45 border-2 border-orange-700"></div>
                )}
              </div>
            ))}

            {/* Power-ups */}
            {powerUps.map(pup => (
              <div
                key={pup.id}
                className="absolute animate-bounce"
                style={{
                  left: `${(pup.lane / 3) * 100 + 20}%`,
                  top: `${pup.y}px`,
                  width: '50px',
                  height: '50px'
                }}
              >
                {pup.type === 'shield' ? (
                  <Shield className="w-full h-full text-yellow-300 drop-shadow-lg filter drop-shadow-[0_0_8px_rgba(253,224,71,0.6)]" />
                ) : (
                  <Zap className="w-full h-full text-green-400 drop-shadow-lg filter drop-shadow-[0_0_8px_rgba(74,222,128,0.6)]" />
                )}
              </div>
            ))}

            {/* Player */}
            <div
              className="absolute transition-all duration-150"
              style={{
                left: `${(playerPos / 3) * 100 + 12}%`,
                bottom: '20px',
                width: '70px',
                height: '70px'
              }}
            >
              <div className={`w-full h-full rounded-xl border-2 border-opacity-75 transform transition-all duration-100 ${
                invincible
                  ? 'bg-gradient-to-b from-yellow-300 to-yellow-500 border-yellow-400 animate-pulse'
                  : 'bg-gradient-to-b from-cyan-400 to-cyan-600 border-cyan-300'
              } shadow-lg`}>
                <div className="w-full h-full flex items-center justify-center text-2xl">
                  {invincible ? '⭐' : '🏃'}
                </div>
              </div>
            </div>

            {/* Game Over / Menu overlay */}
            {(gameState === 'menu' || gameState === 'gameOver') && (
              <div className="absolute inset-0 bg-black bg-opacity-70 flex flex-col items-center justify-center z-50 backdrop-blur-sm">
                <div className="text-center">
                  {gameState === 'gameOver' && (
                    <>
                      <div className="text-5xl font-bold text-red-500 mb-4">GAME OVER</div>
                      <div className="text-2xl text-cyan-400 mb-2">Final Score</div>
                      <div className="text-4xl font-bold text-white mb-8">{score}</div>
                    </>
                  )}
                  {gameState === 'menu' && (
                    <>
                      <div className="text-5xl font-bold bg-gradient-to-r from-cyan-400 to-blue-500 bg-clip-text text-transparent mb-4">
                        VELOCITY
                      </div>
                      <div className="text-cyan-400 mb-8 text-sm font-mono">Ultimate Runner Experience</div>
                    </>
                  )}
                  
                  <button
                    onClick={gameState === 'menu' ? startGame : startGame}
                    className="px-8 py-3 bg-gradient-to-r from-cyan-500 to-blue-500 text-white font-bold rounded-lg hover:from-cyan-400 hover:to-blue-400 transition-all transform hover:scale-105 mb-4 shadow-lg"
                  >
                    {gameState === 'menu' ? 'START GAME' : 'PLAY AGAIN'}
                  </button>

                  {gameState === 'gameOver' && (
                    <button
                      onClick={resetGame}
                      className="px-8 py-3 bg-slate-700 text-cyan-400 font-bold rounded-lg hover:bg-slate-600 transition-all flex items-center gap-2 mx-auto"
                    >
                      <RotateCcw className="w-4 h-4" />
                      MENU
                    </button>
                  )}

                  <div className="mt-8 text-left text-cyan-400 text-sm space-y-2 font-mono">
                    <div>← → Arrow keys to move</div>
                    <div>⚡ Collect power-ups for bonuses</div>
                    <div>⭐ Shield grants 5 sec immunity</div>
                  </div>
                </div>
              </div>
            )}
          </div>
        </div>
      </div>

      {/* Speed indicator */}
      {gameState === 'playing' && (
        <div className="absolute bottom-8 right-8 text-white font-mono text-sm">
          <div className="text-cyan-400 text-xs mb-1">SPEED</div>
          <div className="w-24 h-2 bg-slate-700 rounded-full overflow-hidden border border-cyan-400">
            <div
              className="h-full bg-gradient-to-r from-cyan-500 to-green-500 transition-all duration-200"
              style={{ width: `${((speed - 8) / 7) * 100}%` }}
            ></div>
          </div>
        </div>
      )}
    </div>
  );
}
