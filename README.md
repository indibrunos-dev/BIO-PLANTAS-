<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>BioLab Plantas: El Motor Verde de la Tierra</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --verde-profundo: #1b4332;
            --verde-esmeralda: #2d6a4f;
            --verde-lima: #52b788;
            --cian-energía: #40e0d0;
            --amarillo-solar: #ffd60a;
            --blanco-brillante: #f7f9f6;
            --gris-laboratorio: #e8e8e8;
            --tierra: #8b6f47;
            --texto-principal: #0d1b2a;
            --sombra-suave: rgba(27, 67, 50, 0.15);
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #f7f9f6 0%, #e8f5e9 50%, #f1f8e9 100%);
            color: var(--texto-principal);
            overflow-x: hidden;
        }

        /* Fondo animado con partículas flotantes */
        .fondo-animado {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 0;
        }

        .particula {
            position: absolute;
            width: 8px;
            height: 8px;
            background: radial-gradient(circle, rgba(64, 224, 208, 0.6), rgba(64, 224, 208, 0));
            border-radius: 50%;
            animation: flotar linear infinite;
        }

        @keyframes flotar {
            0% {
                transform: translateY(100vh) translateX(0px);
                opacity: 0;
            }
            10% {
                opacity: 1;
            }
            90% {
                opacity: 1;
            }
            100% {
                transform: translateY(-100vh) translateX(100px);
                opacity: 0;
            }
        }

        /* Contenedor principal */
        .contenedor {
            position: relative;
            z-index: 1;
            max-width: 1400px;
            margin: 0 auto;
            padding: 20px;
        }

        /* Secciones */
        section {
            margin: 40px 0;
            animation: fadeIn 0.8s ease-in;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* ==================== PORTADA PRINCIPAL ==================== */
        .portada {
            text-align: center;
            padding: 60px 40px;
            background: linear-gradient(135deg, rgba(45, 106, 79, 0.1), rgba(64, 224, 208, 0.05));
            border-radius: 20px;
            border: 2px solid rgba(45, 106, 79, 0.2);
            backdrop-filter: blur(10px);
            margin-bottom: 50px;
        }

        .portada h1 {
            font-size: 3.5rem;
            color: var(--verde-profundo);
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
            animation: slideDown 0.8s ease-out;
        }

        .portada .subtitulo {
            font-size: 1.5rem;
            color: var(--verde-esmeralda);
            margin-bottom: 20px;
            font-weight: 300;
        }

        .portada .descripcion {
            font-size: 1.1rem;
            color: var(--texto-principal);
            max-width: 700px;
            margin: 0 auto 40px;
            line-height: 1.6;
        }

        .boton-principal {
            display: inline-block;
            padding: 18px 40px;
            background: linear-gradient(135deg, var(--verde-esmeralda), var(--verde-lima));
            color: white;
            border: none;
            border-radius: 50px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 8px 25px rgba(45, 106, 79, 0.3);
            margin: 10px;
        }

        .boton-principal:hover {
            transform: translateY(-3px);
            box-shadow: 0 12px 35px rgba(45, 106, 79, 0.4);
        }

        .boton-principal:active {
            transform: translateY(-1px);
        }

        /* Tarjetas de datos rápidos */
        .tarjetas-rapidas {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-top: 40px;
        }

        .tarjeta-rapida {
            background: rgba(255, 255, 255, 0.8);
            border: 2px solid var(--verde-lima);
            border-radius: 15px;
            padding: 25px;
            text-align: center;
            transition: all 0.3s ease;
            backdrop-filter: blur(10px);
        }

        .tarjeta-rapida:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(82, 183, 136, 0.3);
            border-color: var(--cian-energía);
        }

        .tarjeta-rapida strong {
            color: var(--verde-profundo);
            display: block;
            margin-bottom: 10px;
        }

        /* ==================== PLANTA INTERACTIVA ==================== */
        .simulador-planta {
            background: linear-gradient(to bottom, rgba(64, 224, 208, 0.05), rgba(139, 111, 71, 0.1));
            border-radius: 20px;
            padding: 60px 40px;
            text-align: center;
            border: 2px solid rgba(45, 106, 79, 0.2);
            margin-bottom: 50px;
        }

        .simulador-planta h2 {
            color: var(--verde-profundo);
            margin-bottom: 40px;
            font-size: 2rem;
        }

        .planta-svg {
            max-width: 400px;
            margin: 0 auto 30px;
            filter: drop-shadow(0 10px 20px rgba(27, 67, 50, 0.1));
        }

        svg {
            display: block;
            margin: 0 auto;
        }

        /* Estilos interactivos de la planta */
        .parte-planta {
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .raiz {
            fill: var(--tierra);
            filter: drop-shadow(0 5px 10px rgba(139, 111, 71, 0.3));
        }

        .raiz:hover {
            fill: #a0854a;
            filter: drop-shadow(0 8px 15px rgba(139, 111, 71, 0.5));
        }

        .tallo {
            fill: var(--verde-esmeralda);
            filter: drop-shadow(0 5px 10px rgba(45, 106, 79, 0.3));
        }

        .tallo:hover {
            fill: var(--verde-lima);
            filter: drop-shadow(0 8px 15px rgba(82, 183, 136, 0.5));
        }

        .hoja {
            fill: var(--verde-lime);
            filter: drop-shadow(0 5px 10px rgba(82, 183, 136, 0.3));
            animation: balanceo 3s ease-in-out infinite;
            transform-origin: 50% 0%;
        }

        .hoja:hover {
            fill: var(--cian-energía);
            filter: drop-shadow(0 8px 15px rgba(64, 224, 208, 0.5));
            animation: none;
        }

        @keyframes balanceo {
            0%, 100% {
                transform: rotate(0deg);
            }
            50% {
                transform: rotate(5deg);
            }
        }

        /* Tarjeta de información emergente */
        .info-emergente {
            position: fixed;
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border: 2px solid var(--verde-lima);
            border-radius: 15px;
            padding: 20px;
            max-width: 300px;
            box-shadow: 0 15px 40px rgba(27, 67, 50, 0.25);
            pointer-events: none;
            z-index: 100;
            animation: aparecer 0.3s ease-out;
        }

        @keyframes aparecer {
            from {
                opacity: 0;
                transform: scale(0.9);
            }
            to {
                opacity: 1;
                transform: scale(1);
            }
        }

        .info-emergente.oculta {
            display: none;
        }

        .info-emergente strong {
            color: var(--verde-profundo);
            display: block;
            margin-bottom: 10px;
            font-size: 1.1rem;
        }

        .info-emergente p {
            color: var(--texto-principal);
            font-size: 0.95rem;
            line-height: 1.5;
        }

        /* ==================== PANEL BENEFICIOS BIOLÓGICOS ==================== */
        .beneficios {
            background: linear-gradient(135deg, rgba(82, 183, 136, 0.1), rgba(64, 224, 208, 0.1));
            border-radius: 20px;
            padding: 50px 40px;
            margin-bottom: 50px;
        }

        .beneficios h2 {
            color: var(--verde-profundo);
            text-align: center;
            margin-bottom: 40px;
            font-size: 2rem;
        }

        .grid-beneficios {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
        }

        .beneficio-card {
            background: rgba(255, 255, 255, 0.9);
            border-radius: 15px;
            padding: 30px;
            text-align: center;
            border: 2px solid transparent;
            transition: all 0.3s ease;
            backdrop-filter: blur(10px);
            box-shadow: 0 5px 15px rgba(27, 67, 50, 0.1);
        }

        .beneficio-card:hover {
            transform: translateY(-8px);
            border-color: var(--cian-energía);
            box-shadow: 0 15px 35px rgba(27, 67, 50, 0.2);
        }

        .beneficio-icon {
            font-size: 3rem;
            margin-bottom: 15px;
        }

        .beneficio-card strong {
            display: block;
            color: var(--verde-profundo);
            margin-bottom: 12px;
            font-size: 1.2rem;
        }

        .beneficio-card p {
            color: var(--texto-principal);
            line-height: 1.6;
            font-size: 0.95rem;
        }

        /* ==================== ANATOMÍA MICROSCÓPICA ==================== */
        .estoma-section {
            background: linear-gradient(135deg, rgba(45, 106, 79, 0.1), rgba(64, 224, 208, 0.05));
            border-radius: 20px;
            padding: 50px 40px;
            margin-bottom: 50px;
            text-align: center;
        }

        .estoma-section h2 {
            color: var(--verde-profundo);
            margin-bottom: 30px;
            font-size: 2rem;
        }

        .estoma-section p {
            max-width: 600px;
            margin: 0 auto 40px;
            color: var(--texto-principal);
            line-height: 1.7;
            font-size: 1.05rem;
        }

        .estoma-visual {
            max-width: 400px;
            margin: 0 auto 30px;
        }

        .estoma-canvas {
            background: radial-gradient(circle, rgba(255, 255, 255, 0.9), rgba(230, 245, 230, 0.9));
            border: 2px solid var(--verde-lima);
            border-radius: 15px;
            width: 100%;
            height: 300px;
            box-shadow: 0 10px 30px rgba(27, 67, 50, 0.15);
        }

        .controles-estoma {
            margin-top: 30px;
        }

        .boton-estoma {
            padding: 12px 30px;
            background: var(--verde-esmeralda);
            color: white;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s ease;
            font-size: 1rem;
            box-shadow: 0 5px 15px rgba(45, 106, 79, 0.3);
        }

        .boton-estoma:hover {
            background: var(--verde-lima);
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(82, 183, 136, 0.4);
        }

        .boton-estoma.abierto {
            background: var(--cian-energía);
            color: var(--verde-profundo);
        }

        /* ==================== SIMULACIÓN FOTOSÍNTESIS ==================== */
        .fotosintesis-section {
            background: linear-gradient(135deg, rgba(82, 183, 136, 0.08), rgba(255, 214, 10, 0.05));
            border-radius: 20px;
            padding: 50px 40px;
            margin-bottom: 50px;
        }

        .fotosintesis-section h2 {
            color: var(--verde-profundo);
            text-align: center;
            margin-bottom: 30px;
            font-size: 2rem;
        }

        .canvas-fotosintesis {
            background: linear-gradient(to bottom, rgba(100, 200, 255, 0.1), rgba(139, 111, 71, 0.1));
            border: 2px solid rgba(45, 106, 79, 0.3);
            border-radius: 15px;
            width: 100%;
            height: 500px;
            display: block;
            margin-bottom: 30px;
            box-shadow: 0 10px 30px rgba(27, 67, 50, 0.15);
        }

        .paso-actual {
            background: rgba(255, 255, 255, 0.9);
            border-radius: 15px;
            padding: 25px;
            margin-bottom: 30px;
            border-left: 4px solid var(--verde-lima);
            text-align: center;
        }

        .paso-actual strong {
            display: block;
            color: var(--verde-profundo);
            margin-bottom: 10px;
            font-size: 1.2rem;
        }

        .paso-actual p {
            color: var(--texto-principal);
            line-height: 1.6;
            margin-bottom: 15px;
        }

        .analogia {
            background: linear-gradient(135deg, rgba(255, 214, 10, 0.1), rgba(64, 224, 208, 0.1));
            border-radius: 10px;
            padding: 15px;
            margin-top: 15px;
            border: 1px dashed var(--amarillo-solar);
            font-style: italic;
            color: var(--texto-principal);
        }

        .controles-simulacion {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-bottom: 30px;
        }

        .control-grupo {
            background: rgba(255, 255, 255, 0.9);
            border-radius: 15px;
            padding: 25px;
            border: 2px solid rgba(45, 106, 79, 0.1);
            transition: all 0.3s ease;
        }

        .control-grupo:hover {
            border-color: var(--verde-lima);
            box-shadow: 0 5px 15px rgba(82, 183, 136, 0.2);
        }

        .control-grupo label {
            display: block;
            color: var(--verde-profundo);
            font-weight: 600;
            margin-bottom: 15px;
        }

        .slider {
            width: 100%;
            height: 6px;
            border-radius: 3px;
            background: var(--gris-laboratorio);
            outline: none;
            -webkit-appearance: none;
            appearance: none;
        }

        .slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background: var(--verde-lima);
            cursor: pointer;
            box-shadow: 0 2px 8px rgba(82, 183, 136, 0.4);
            transition: all 0.2s ease;
        }

        .slider::-webkit-slider-thumb:hover {
            background: var(--cian-energía);
            transform: scale(1.2);
        }

        .slider::-moz-range-thumb {
            width: 20px;
            height: 20px;
            border-radius: 50%;
            background: var(--verde-lima);
            cursor: pointer;
            border: none;
            box-shadow: 0 2px 8px rgba(82, 183, 136, 0.4);
            transition: all 0.2s ease;
        }

        .slider::-moz-range-thumb:hover {
            background: var(--cian-energía);
            transform: scale(1.2);
        }

        .valor-actual {
            display: block;
            text-align: center;
            margin-top: 10px;
            color: var(--verde-esmeralda);
            font-weight: 600;
        }

        .botones-control {
            display: flex;
            gap: 15px;
            justify-content: center;
            flex-wrap: wrap;
            margin-bottom: 30px;
        }

        .boton-control {
            padding: 12px 25px;
            border: 2px solid var(--verde-esmeralda);
            background: transparent;
            color: var(--verde-esmeralda);
            border-radius: 25px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s ease;
        }

        .boton-control:hover {
            background: var(--verde-esmeralda);
            color: white;
            transform: translateY(-2px);
        }

        .boton-control.activo {
            background: var(--verde-esmeralda);
            color: white;
        }

        .estado-planta {
            text-align: center;
            padding: 20px;
            background: rgba(255, 255, 255, 0.9);
            border-radius: 10px;
            border-left: 4px solid var(--cian-energía);
        }

        .estado-planta p {
            color: var(--texto-principal);
            margin-bottom: 10px;
        }

        .estado-indicador {
            display: inline-block;
            padding: 8px 16px;
            background: var(--cian-energía);
            color: var(--verde-profundo);
            border-radius: 20px;
            font-weight: 600;
            font-size: 0.9rem;
        }

        /* ==================== EXPLICACIÓN LÍNEA ==================== */
        .linea-beneficio {
            background: linear-gradient(135deg, rgba(82, 183, 136, 0.1), rgba(255, 214, 10, 0.1));
            border-radius: 20px;
            padding: 50px 40px;
            margin-bottom: 50px;
        }

        .linea-beneficio h2 {
            color: var(--verde-profundo);
            text-align: center;
            margin-bottom: 40px;
            font-size: 2rem;
        }

        .pasos-beneficio {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }

        .paso-beneficio {
            background: rgba(255, 255, 255, 0.9);
            border-radius: 15px;
            padding: 25px;
            text-align: center;
            border: 2px solid var(--verde-lima);
            transition: all 0.3s ease;
            position: relative;
        }

        .paso-beneficio:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(82, 183, 136, 0.3);
        }

        .numero-paso {
            display: inline-block;
            width: 40px;
            height: 40px;
            background: var(--verde-esmeralda);
            color: white;
            border-radius: 50%;
            line-height: 40px;
            font-weight: 600;
            margin-bottom: 15px;
        }

        .paso-beneficio strong {
            display: block;
            color: var(--verde-profundo);
            margin-bottom: 10px;
        }

        .paso-beneficio p {
            color: var(--texto-principal);
            font-size: 0.95rem;
            line-height: 1.5;
        }

        /* ==================== QUIZ ==================== */
        .quiz-section {
            background: linear-gradient(135deg, rgba(45, 106, 79, 0.1), rgba(64, 224, 208, 0.1));
            border-radius: 20px;
            padding: 50px 40px;
            margin-bottom: 50px;
        }

        .quiz-section h2 {
            color: var(--verde-profundo);
            text-align: center;
            margin-bottom: 10px;
            font-size: 2rem;
        }

        .contador-quiz {
            text-align: center;
            color: var(--verde-esmeralda);
            margin-bottom: 30px;
            font-weight: 600;
        }

        .pregunta-container {
            background: rgba(255, 255, 255, 0.95);
            border-radius: 15px;
            padding: 30px;
            margin-bottom: 30px;
            border: 2px solid rgba(45, 106, 79, 0.2);
        }

        .pregunta-container.oculta {
            display: none;
        }

        .pregunta-texto {
            color: var(--verde-profundo);
            font-size: 1.3rem;
            font-weight: 600;
            margin-bottom: 25px;
        }

        .opciones {
            display: grid;
            gap: 15px;
        }

        .opcion {
            background: var(--gris-laboratorio);
            border: 2px solid transparent;
            border-radius: 10px;
            padding: 15px 20px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-size: 1rem;
            color: var(--texto-principal);
        }

        .opcion:hover {
            border-color: var(--verde-lima);
            background: rgba(82, 183, 136, 0.1);
        }

        .opcion.seleccionada {
            background: var(--verde-lima);
            color: white;
            border-color: var(--verde-esmeralda);
        }

        .opcion.correcta {
            background: var(--verde-lima);
            color: white;
            border-color: var(--verde-esmeralda);
        }

        .opcion.incorrecta {
            background: #ff6b6b;
            color: white;
            border-color: #c92a2a;
        }

        .retroalimentacion {
            margin-top: 20px;
            padding: 15px;
            border-radius: 10px;
            font-weight: 600;
            display: none;
            animation: slideDown 0.3s ease-out;
        }

        .retroalimentacion.correcta {
            background: rgba(82, 183, 136, 0.2);
            color: var(--verde-profundo);
            display: block;
        }

        .retroalimentacion.incorrecta {
            background: rgba(255, 107, 107, 0.2);
            color: #c92a2a;
            display: block;
        }

        .botones-quiz {
            display: flex;
            gap: 15px;
            justify-content: center;
            margin-top: 25px;
        }

        .boton-quiz {
            padding: 12px 25px;
            background: var(--verde-esmeralda);
            color: white;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-weight: 600;
            transition: all 0.3s ease;
            font-size: 1rem;
        }

        .boton-quiz:hover {
            background: var(--verde-lima);
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(82, 183, 136, 0.3);
        }

        .boton-quiz:disabled {
            background: var(--gris-laboratorio);
            color: var(--texto-principal);
            cursor: not-allowed;
            opacity: 0.6;
        }

        .resultados-finales {
            display: none;
            background: linear-gradient(135deg, rgba(82, 183, 136, 0.2), rgba(64, 224, 208, 0.2));
            border-radius: 15px;
            padding: 40px;
            text-align: center;
            animation: aparecer 0.5s ease-out;
        }

        .resultados-finales.mostrar {
            display: block;
        }

        .resultados-finales h3 {
            color: var(--verde-profundo);
            font-size: 1.8rem;
            margin-bottom: 20px;
        }

        .puntuacion-final {
            display: inline-block;
            width: 100px;
            height: 100px;
            line-height: 100px;
            background: var(--verde-lima);
            color: white;
            border-radius: 50%;
            font-size: 2rem;
            font-weight: 700;
            margin-bottom: 20px;
        }

        .mensaje-final {
            color: var(--texto-principal);
            font-size: 1.1rem;
            margin-bottom: 20px;
            line-height: 1.6;
        }

        /* ==================== RESUMEN Y CRÉDITOS ==================== */
        .resumen-section {
            background: linear-gradient(135deg, rgba(82, 183, 136, 0.1), rgba(255, 214, 10, 0.1));
            border-radius: 20px;
            padding: 50px 40px;
            margin-bottom: 50px;
            text-align: center;
        }

        .resumen-section h2 {
            color: var(--verde-profundo);
            margin-bottom: 30px;
            font-size: 2rem;
        }

        .puntos-aprendizaje {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 25px;
            margin-bottom: 40px;
        }

        .punto-aprendizaje {
            background: rgba(255, 255, 255, 0.9);
            border-radius: 15px;
            padding: 25px;
            border: 2px solid var(--verde-lima);
            text-align: center;
        }

        .punto-aprendizaje strong {
            display: block;
            color: var(--verde-profundo);
            margin-bottom: 10px;
        }

        .creditos {
            background: rgba(255, 255, 255, 0.95);
            border-radius: 20px;
            padding: 50px 40px;
            border: 2px solid rgba(45, 106, 79, 0.2);
            text-align: center;
        }

        .creditos h3 {
            color: var(--verde-profundo);
            margin-bottom: 20px;
            font-size: 1.5rem;
        }

        .creditos-input {
            width: 100%;
            padding: 12px;
            margin-bottom: 15px;
            border: 2px solid var(--verde-lima);
            border-radius: 10px;
            font-size: 1rem;
            transition: all 0.3s ease;
        }

        .creditos-input:focus {
            outline: none;
            border-color: var(--cian-energía);
            box-shadow: 0 0 10px rgba(64, 224, 208, 0.3);
        }

        .notas-didacticas {
            background: rgba(255, 214, 10, 0.1);
            border-left: 4px solid var(--amarillo-solar);
            border-radius: 10px;
            padding: 20px;
            margin-top: 30px;
            text-align: left;
        }

        .notas-didacticas strong {
            display: block;
            color: var(--verde-profundo);
            margin-bottom: 10px;
        }

        .notas-didacticas p {
            color: var(--texto-principal);
            font-size: 0.95rem;
            line-height: 1.6;
            margin-bottom: 10px;
        }

        /* ==================== RESPONSIVE ==================== */
        @media (max-width: 768px) {
            .portada h1 {
                font-size: 2.2rem;
            }

            .portada .subtitulo {
                font-size: 1.2rem;
            }

            .contenedor {
                padding: 15px;
            }

            section {
                margin: 25px 0;
            }

            .canvas-fotosintesis,
            .estoma-canvas {
                height: 300px;
            }

            .paso-actual,
            .beneficio-card,
            .control-grupo {
                padding: 20px;
            }

            .botones-quiz,
            .botones-control {
                flex-direction: column;
            }

            .boton-quiz,
            .boton-control {
                width: 100%;
            }
        }

        /* Línea horizontal visual */
        .linea-visual {
            height: 2px;
            background: linear-gradient(90deg, transparent, var(--verde-lima), transparent);
            margin: 40px 0;
        }

        /* Animación de pulso */
        @keyframes pulso {
            0%, 100% {
                opacity: 1;
            }
            50% {
                opacity: 0.6;
            }
        }

        .pulsante {
            animation: pulso 2s ease-in-out infinite;
        }

        /* Scroll suave */
        html {
            scroll-behavior: smooth;
        }
    </style>
</head>
<body>
    <!-- Fondo animado con partículas -->
    <div class="fondo-animado" id="fondoAnimado"></div>

    <!-- Contenedor principal -->
    <div class="contenedor">
        <!-- ==================== PORTADA ==================== -->
        <section class="portada">
            <h1>🌿 BioLab Plantas</h1>
            <p class="subtitulo">Viaje interactivo al motor verde de la Tierra</p>
            <p class="descripcion">
                Descubre cómo las plantas transforman la luz del Sol en alimento, purifican el aire que respiramos y sostienen la vida en nuestro planeta a través de un laboratorio virtual interactivo.
            </p>
            <button class="boton-principal" onclick="desplazarASimulador()">
                ▶ Iniciar exploración botánica
            </button>
            
            <div class="tarjetas-rapidas">
                <div class="tarjeta-rapida">
                    <strong>🌱 Productores Primarios</strong>
                    <p>Base de todos los ecosistemas terrestres</p>
                </div>
                <div class="tarjeta-rapida">
                    <strong>💨 Fábricas de O₂</strong>
                    <p>Producen el oxígeno que respiramos</p>
                </div>
                <div class="tarjeta-rapida">
                    <strong>🌍 Reguladores Climáticos</strong>
                    <p>Absorben CO₂ y controlan la temperatura</p>
                </div>
                <div class="tarjeta-rapida">
                    <strong>🍽️ Base Alimenticia</strong>
                    <p>Sostienen toda la cadena alimenticia</p>
                </div>
            </div>
        </section>

        <!-- ==================== SIMULADOR PLANTA ==================== -->
        <section class="simulador-planta" id="simuladorPlanta">
            <h2>🔬 Explorador de Anatomía Vegetal</h2>
            <p style="color: var(--texto-principal); margin-bottom: 20px;">
                <em>Haz clic o toca las diferentes partes de la planta para conocer sus funciones vitales</em>
            </p>
            
            <svg class="planta-svg" viewBox="0 0 300 400" xmlns="http://www.w3.org/2000/svg">
                <!-- Raíz -->
                <g class="parte-planta" onclick="mostrarInfo(event, 'raiz')">
                    <path class="raiz" d="M 150 250 Q 100 300 80 380 M 150 250 Q 150 320 140 380 M 150 250 Q 200 300 220 380" stroke="var(--tierra)" stroke-width="8" fill="none" stroke-linecap="round"/>
                    <ellipse class="raiz" cx="150" cy="240" rx="25" ry="20"/>
                </g>

                <!-- Tallo -->
                <g class="parte-planta" onclick="mostrarInfo(event, 'tallo')">
                    <rect class="tallo" x="140" y="100" width="20" height="150" rx="10"/>
                </g>

                <!-- Hojas -->
                <g class="parte-planta" onclick="mostrarInfo(event, 'hoja')">
                    <!-- Hoja izquierda superior -->
                    <ellipse class="hoja" cx="100" cy="130" rx="35" ry="20" transform="rotate(-40 100 130)"/>
                    <!-- Hoja derecha superior -->
                    <ellipse class="hoja" cx="200" cy="130" rx="35" ry="20" transform="rotate(40 200 130)"/>
                    <!-- Hoja izquierda media -->
                    <ellipse class="hoja" cx="90" cy="170" rx="40" ry="22" transform="rotate(-45 90 170)"/>
                    <!-- Hoja derecha media -->
                    <ellipse class="hoja" cx="210" cy="170" rx="40" ry="22" transform="rotate(45 210 170)"/>
                    <!-- Hoja superior central -->
                    <ellipse class="hoja" cx="150" cy="80" rx="30" ry="25" transform="rotate(0 150 80)"/>
                </g>

                <!-- Decoración - partículas de energía -->
                <circle cx="80" cy="100" r="3" fill="var(--amarillo-solar)" opacity="0.6"/>
                <circle cx="220" cy="110" r="3" fill="var(--amarillo-solar)" opacity="0.6"/>
                <circle cx="150" cy="60" r="2" fill="var(--amarillo-solar)" opacity="0.7"/>
            </svg>

            <p style="color: var(--texto-principal); font-style: italic; margin-top: 20px;">
                ✨ Las diferentes partes de la planta trabajan juntas en perfecto equilibrio
            </p>
        </section>

        <!-- Info emergente -->
        <div class="info-emergente oculta" id="infoEmergente">
            <strong id="infoTitulo">Parte</strong>
            <p id="infoTexto">Descripción</p>
        </div>

        <!-- ==================== BENEFICIOS BIOLÓGICOS ==================== -->
        <section class="beneficios">
            <h2>🌍 Grandes Beneficios de las Plantas para la Vida</h2>
            
            <div class="grid-beneficios">
                <div class="beneficio-card">
                    <div class="beneficio-icon">💨</div>
                    <strong>Purificación del Aire</strong>
                    <p>Absorben dióxido de carbono (CO₂) de la atmósfera y liberan oxígeno (O₂) que respiramos.</p>
                </div>
                
                <div class="beneficio-card">
                    <div class="beneficio-icon">💧</div>
                    <strong>Ciclo del Agua</strong>
                    <p>Liberan vapor de agua por transpiración, regulando el ciclo hidrológico y favoreciendo la lluvia.</p>
                </div>
                
                <div class="beneficio-card">
                    <div class="beneficio-icon">🍏</div>
                    <strong>Alimento y Sustento</strong>
                    <p>Producen glucosa mediante fotosíntesis, base energética para todos los seres vivos.</p>
                </div>
                
                <div class="beneficio-card">
                    <div class="beneficio-icon">🌳</div>
                    <strong>Protección del Suelo</strong>
                    <p>Las raíces evitan la erosión y enriquecen el terreno con materia orgánica.</p>
                </div>
                
                <div class="beneficio-card">
                    <div class="beneficio-icon">💊</div>
                    <strong>Medicina Natural</strong>
                    <p>Origen de innumerables medicamentos esenciales para la salud humana.</p>
                </div>
            </div>
        </section>

        <div class="linea-visual"></div>

        <!-- ==================== ANATOMÍA MICROSCÓPICA ==================== -->
        <section class="estoma-section">
            <h2>🔍 ¿Por Dónde Respiran las Plantas? El Estoma</h2>
            
            <p>
                En el envés de las hojas existen millones de poros microscópicos llamados <strong>estomas</strong>. 
                Estas pequeñas puertas se abren y cierran para permitir el intercambio de gases: 
                entra dióxido de carbono (CO₂) y salen oxígeno (O₂) y vapor de agua.
            </p>

            <div class="estoma-visual">
                <canvas class="estoma-canvas" id="canvasEstoma"></canvas>
            </div>

            <div class="controles-estoma">
                <button class="boton-estoma" id="botonEstoma" onclick="toggleEstoma()">
                    Abrir estoma
                </button>
            </div>

            <div style="background: rgba(255, 255, 255, 0.8); border-radius: 10px; padding: 20px; margin-top: 20px;">
                <p style="color: var(--texto-principal); font-size: 0.95rem; line-height: 1.6;">
                    <strong>Dato fascinante:</strong> Una sola hoja puede tener entre 100,000 y 300,000 estomas. 
                    Se abren durante el día para captar CO₂ y se cierran por la noche para evitar perder agua innecesariamente.
                </p>
            </div>
        </section>

        <div class="linea-visual"></div>

        <!-- ==================== SIMULACIÓN FOTOSÍNTESIS ==================== -->
        <section class="fotosintesis-section">
            <h2>⚡ Simulación Dinámica: La Fotosíntesis en Acción</h2>

            <!-- Canvas de la simulación -->
            <canvas class="canvas-fotosintesis" id="canvasFotosintesis"></canvas>

            <!-- Panel explicativo dinámico -->
            <div class="paso-actual">
                <strong id="nombroPaso">Paso 1: Absorción de Savia Bruta</strong>
                <p id="descripcionPaso">
                    Las raíces absorben agua (H₂O) y sales minerales del suelo, formando la savia bruta que sube por el tallo.
                </p>
                <div class="analogia" id="analogia">
                    <strong>🔬 Analogía didáctica:</strong> Imagina que la hoja es una cocina solar. 
                    El agua y el CO₂ son ingredientes crudos, la luz solar es el fuego, y la glucosa es el platillo final.
                </div>
            </div>

            <!-- Controles de simulación -->
            <div class="controles-simulacion">
                <div class="control-grupo">
                    <label for="sliderLuz">☀️ Intensidad de Luz Solar</label>
                    <input type="range" id="sliderLuz" class="slider" min="0" max="100" value="50" 
                           oninput="actualizarLuz(this.value)">
                    <span class="valor-actual" id="valorLuz">50%</span>
                </div>

                <div class="control-grupo">
                    <label for="sliderAgua">💧 Nivel de Agua/Riego</label>
                    <input type="range" id="sliderAgua" class="slider" min="0" max="100" value="50" 
                           oninput="actualizarAgua(this.value)">
                    <span class="valor-actual" id="valorAgua">50%</span>
                </div>

                <div class="control-grupo">
                    <label for="sliderCO2">💨 Niveles de CO₂</label>
                    <input type="range" id="sliderCO2" class="slider" min="0" max="100" value="50" 
                           oninput="actualizarCO2(this.value)">
                    <span class="valor-actual" id="valorCO2">50%</span>
                </div>
            </div>

            <!-- Botones de control -->
            <div class="botones-control">
                <button class="boton-control activo" id="btnIniciar" onclick="iniciarFotosintesis()">
                    ▶ Iniciar Fotosíntesis
                </button>
                <button class="boton-control" id="btnPausar" onclick="pausarFotosintesis()" disabled>
                    ⏸ Pausar
                </button>
                <button class="boton-control" id="btnReiniciar" onclick="reiniciarFotosintesis()">
                    🔄 Reiniciar
                </button>
            </div>

            <!-- Estado de la planta -->
            <div class="estado-planta">
                <p><strong>Estado de la Planta:</strong></p>
                <span class="estado-indicador" id="estadoPlanta">Estable</span>
            </div>
        </section>

        <div class="linea-visual"></div>

        <!-- ==================== BENEFICIO AMBIENTAL ==================== -->
        <section class="linea-beneficio">
            <h2>🌱 La Cadena de Beneficio Ambiental</h2>

            <div class="pasos-beneficio">
                <div class="paso-beneficio">
                    <div class="numero-paso">1</div>
                    <strong>Captura de Energía</strong>
                    <p>La luz solar golpea los cloroplastos y activa la fotosíntesis.</p>
                </div>

                <div class="paso-beneficio">
                    <div class="numero-paso">2</div>
                    <strong>Absorción de CO₂</strong>
                    <p>Se captura el carbono atmosférico dañino para el planeta.</p>
                </div>

                <div class="paso-beneficio">
                    <div class="numero-paso">3</div>
                    <strong>Liberación de O₂</strong>
                    <p>Se produce oxígeno puro que respiramos todos los seres vivos.</p>
                </div>

                <div class="paso-beneficio">
                    <div class="numero-paso">4</div>
                    <strong>Producción de Alimento</strong>
                    <p>Se genera glucosa que alimenta a la planta y a toda la cadena alimenticia.</p>
                </div>

                <div class="paso-beneficio">
                    <div class="numero-paso">5</div>
                    <strong>Regulación Climática</strong>
                    <p>Se reduce CO₂ en la atmósfera, combatiendo el cambio climático.</p>
                </div>

                <div class="paso-beneficio">
                    <div class="numero-paso">6</div>
                    <strong>Vida Sostenible</strong>
                    <p>El equilibrio se mantiene gracias a los millones de plantas en el planeta.</p>
                </div>
            </div>

            <div style="background: rgba(255, 255, 255, 0.9); border-radius: 15px; padding: 30px; text-align: center; border-left: 4px solid var(--cian-energía);">
                <strong style="color: var(--verde-profundo); display: block; margin-bottom: 10px;">
                    🌍 Conclusión: Un Ciclo Perfecto
                </strong>
                <p style="color: var(--texto-principal); line-height: 1.7;">
                    Las plantas son máquinas vivientes capaces de convertir energía solar en energía química, 
                    alimentarse a sí mismas y, en el proceso, purificar nuestro planeta. Sin plantas, no habría 
                    oxígeno, no habría alimento, y la vida tal como la conocemos no sería posible.
                </p>
            </div>
        </section>

        <div class="linea-visual"></div>

        <!-- ==================== QUIZ ==================== -->
        <section class="quiz-section">
            <h2>📝 Mini Quiz de Comprensión</h2>
            <p style="text-align: center; color: var(--texto-principal); margin-bottom: 20px;">
                Verifica tu comprensión del increíble mundo de la fotosíntesis
            </p>
            
            <div class="contador-quiz">
                <span id="preguntaActual">Pregunta 1</span> de <span id="totalPreguntas">5</span>
            </div>

            <!-- Preguntas -->
            <div id="contenedorPreguntas"></div>

            <!-- Resultados finales -->
            <div class="resultados-finales" id="resultadosFinales">
                <h3>🎉 ¡Excelente trabajo, científico!</h3>
                <div class="puntuacion-final" id="puntuacionFinal">0/5</div>
                <div class="mensaje-final" id="mensajeFinal">
                    Felicitaciones por completar el quiz. ¡Ahora eres un experto en fotosíntesis!
                </div>
                <button class="boton-quiz" onclick="reiniciarQuiz()">
                    🔄 Reintentar Quiz
                </button>
            </div>
        </section>

        <div class="linea-visual"></div>

        <!-- ==================== RESUMEN Y CRÉDITOS ==================== -->
        <section class="resumen-section">
            <h2>📚 Lo Que Aprendiste</h2>

            <div class="puntos-aprendizaje">
                <div class="punto-aprendizaje">
                    <strong>🌿 Anatomía Vegetal</strong>
                    <p>Raíces, tallos y hojas trabajan juntos en perfecto equilibrio.</p>
                </div>

                <div class="punto-aprendizaje">
                    <strong>⚡ Fotosíntesis</strong>
                    <p>Proceso químico que convierte luz solar en alimento y oxígeno.</p>
                </div>

                <div class="punto-aprendizaje">
                    <strong>🔍 Estomas</strong>
                    <p>Poros microscópicos que permiten el intercambio de gases.</p>
                </div>

                <div class="punto-aprendizaje">
                    <strong>🌍 Importancia Global</strong>
                    <p>Las plantas son vitales para la vida y el equilibrio del planeta.</p>
                </div>

                <div class="punto-aprendizaje">
                    <strong>💚 Sostenibilidad</strong>
                    <p>Debemos proteger las plantas para un futuro saludable.</p>
                </div>
            </div>
        </section>

        <!-- ==================== CRÉDITOS ==================== -->
        <section class="creditos">
            <h3>📋 Información del Proyecto</h3>
            
            <div style="max-width: 500px; margin: 0 auto;">
                <label style="display: block; text-align: left; color: var(--verde-profundo); font-weight: 600; margin-bottom: 8px;">
                    Nombre del Diseñador:
                </label>
                <input type="text" class="creditos-input" placeholder="Tu nombre o equipo" id="diseñador">

                <label style="display: block; text-align: left; color: var(--verde-profundo); font-weight: 600; margin-bottom: 8px;">
                    Grado/Curso:
                </label>
                <input type="text" class="creditos-input" placeholder="Ej: 5° de Primaria, 1° de Secundaria" id="grado">

                <label style="display: block; text-align: left; color: var(--verde-profundo); font-weight: 600; margin-bottom: 8px;">
                    Institución Educativa:
                </label>
                <input type="text" class="creditos-input" placeholder="Nombre de la escuela/colegio" id="institucion">

                <label style="display: block; text-align: left; color: var(--verde-profundo); font-weight: 600; margin-bottom: 8px;">
                    Año:
                </label>
                <input type="text" class="creditos-input" placeholder="2026" id="anio">
            </div>

            <div class="notas-didacticas">
                <strong>📖 Guía de Publicación en GitHub Pages (5 Pasos Sencillos):</strong>
                <p>
                    <strong>Paso 1:</strong> Crea un repositorio nuevo en GitHub llamado "biolab-plantas" 
                    (o el nombre que prefieras).
                </p>
                <p>
                    <strong>Paso 2:</strong> Descarga este archivo index.html en tu computadora y guárdalo 
                    en una carpeta vacía.
                </p>
                <p>
                    <strong>Paso 3:</strong> Copia el archivo a tu repositorio de GitHub (puedes usar GitHub Desktop 
                    o el navegador web).
                </p>
                <p>
                    <strong>Paso 4:</strong> Ve a Configuración (Settings) del repositorio → Pages → selecciona 
                    "main" como rama de publicación.
                </p>
                <p>
                    <strong>Paso 5:</strong> ¡Listo! Tu sitio estará disponible en: 
                    https://tu-usuario.github.io/biolab-plantas
                </p>

                <p style="margin-top: 15px; padding-top: 15px; border-top: 1px solid rgba(255, 214, 10, 0.3);">
                    <strong>💡 Nota Didáctica:</strong> Esta aplicación web educativa está diseñada para 
                    estudiantes de primaria avanzada y secundaria. Combina ciencia rigurosa con interactividad 
                    visual para hacer la fotosíntesis accesible y emocionante. Todos los conceptos son científicamente 
                    precisos y están presentados de manera comprensible.
                </p>
            </div>
        </section>
    </div>

    <!-- ==================== JAVASCRIPT ==================== -->
    <script>
        // ==================== GENERADOR DE PARTÍCULAS ==================== 
        function generarParticulas() {
            const fondo = document.getElementById('fondoAnimado');
            const numParticulas = 20;

            for (let i = 0; i < numParticulas; i++) {
                const particula = document.createElement('div');
                particula.className = 'particula';
                
                const tamaño = Math.random() * 6 + 4;
                const izquierda = Math.random() * 100;
                const duracion = Math.random() * 10 + 15;
                const retraso = Math.random() * 5;
                
                particula.style.width = tamaño + 'px';
                particula.style.height = tamaño + 'px';
                particula.style.left = izquierda + '%';
                particula.style.top = '-10px';
                particula.style.animationDuration = duracion + 's';
                particula.style.animationDelay = retraso + 's';
                
                fondo.appendChild(particula);
            }
        }

        // ==================== SISTEMA DE INFORMACIÓN EMERGENTE ==================== 
        const informacionPartes = {
            raiz: {
                titulo: '🌾 Raíz',
                texto: 'Absorbe agua (H₂O) y sales minerales del suelo, formando la savia bruta. También fija la planta al terreno y la mantiene estable.'
            },
            tallo: {
                titulo: '🎯 Tallo',
                texto: 'Transporta el agua y nutrientes desde las raíces hacia las hojas. Sostiene la estructura de la planta y la mantiene erguida hacia el Sol.'
            },
            hoja: {
                titulo: '🍃 Hojas',
                texto: 'Órganos especializados donde ocurre la fotosíntesis. Capturan la luz solar y contienen millones de cloroplastos que producen oxígeno.'
            }
        };

        function mostrarInfo(event, parte) {
            const info = informacionPartes[parte];
            const elemento = document.getElementById('infoEmergente');
            
            const rect = event.target.getBoundingClientRect();
            elemento.style.left = (rect.left + window.scrollX - 10) + 'px';
            elemento.style.top = (rect.top + window.scrollY - 80) + 'px';
            
            document.getElementById('infoTitulo').textContent = info.titulo;
            document.getElementById('infoTexto').textContent = info.texto;
            elemento.classList.remove('oculta');
            
            setTimeout(() => {
                elemento.classList.add('oculta');
            }, 3000);
        }

        // ==================== ESTOMA CANVAS ==================== 
        let estomaAbierto = false;

        function inicializarEstoma() {
            const canvas = document.getElementById('canvasEstoma');
            dibujarEstoma();
        }

        function dibujarEstoma() {
            const canvas = document.getElementById('canvasEstoma');
            const ctx = canvas.getContext('2d');
            
            canvas.width = canvas.offsetWidth;
            canvas.height = canvas.offsetHeight;
            
            ctx.fillStyle = 'rgba(230, 245, 230, 1)';
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            
            // Células epidérmicas
            const cellSize = 40;
            for (let i = 0; i < canvas.width; i += cellSize) {
                for (let j = 0; j < canvas.height; j += cellSize) {
                    ctx.strokeStyle = 'rgba(82, 183, 136, 0.3)';
                    ctx.lineWidth = 2;
                    ctx.strokeRect(i, j, cellSize, cellSize);
                }
            }
            
            // Estoma
            const centerX = canvas.width / 2;
            const centerY = canvas.height / 2;
            const baseWidth = 40;
            const baseHeight = 60;
            
            // Guardias estomatales
            ctx.fillStyle = 'rgba(45, 106, 79, 0.6)';
            
            if (estomaAbierto) {
                // Estoma abierto
                ctx.beginPath();
                ctx.ellipse(centerX - baseWidth / 2 - 20, centerY, 20, baseHeight / 2, 0, 0, Math.PI * 2);
                ctx.fill();
                
                ctx.beginPath();
                ctx.ellipse(centerX + baseWidth / 2 + 20, centerY, 20, baseHeight / 2, 0, 0, Math.PI * 2);
                ctx.fill();
                
                // Abertura
                ctx.fillStyle = 'rgba(64, 224, 208, 0.4)';
                ctx.beginPath();
                ctx.ellipse(centerX, centerY, baseWidth * 0.6, baseHeight * 0.7, 0, 0, Math.PI * 2);
                ctx.fill();
                
                // Particulas de gas
                ctx.fillStyle = 'rgba(64, 224, 208, 0.7)';
                for (let i = 0; i < 8; i++) {
                    const angle = (i / 8) * Math.PI * 2;
                    const x = centerX + Math.cos(angle) * 80;
                    const y = centerY + Math.sin(angle) * 80;
                    ctx.beginPath();
                    ctx.arc(x, y, 3, 0, Math.PI * 2);
                    ctx.fill();
                }
                
                // Etiqueta
                ctx.fillStyle = 'rgba(45, 106, 79, 0.8)';
                ctx.font = 'bold 14px Arial';
                ctx.textAlign = 'center';
                ctx.fillText('ESTOMA ABIERTO', centerX, 30);
                ctx.fillText('Intercambio de gases activo', centerX, 50);
            } else {
                // Estoma cerrado
                ctx.beginPath();
                ctx.ellipse(centerX - baseWidth / 4, centerY, 15, baseHeight / 2, 0, 0, Math.PI * 2);
                ctx.fill();
                
                ctx.beginPath();
                ctx.ellipse(centerX + baseWidth / 4, centerY, 15, baseHeight / 2, 0, 0, Math.PI * 2);
                ctx.fill();
                
                // Etiqueta
                ctx.fillStyle = 'rgba(45, 106, 79, 0.8)';
                ctx.font = 'bold 14px Arial';
                ctx.textAlign = 'center';
                ctx.fillText('ESTOMA CERRADO', centerX, 30);
                ctx.fillText('Previene pérdida de agua', centerX, 50);
            }
        }

        function toggleEstoma() {
            estomaAbierto = !estomaAbierto;
            const boton = document.getElementById('botonEstoma');
            boton.textContent = estomaAbierto ? 'Cerrar estoma' : 'Abrir estoma';
            boton.classList.toggle('abierto');
            dibujarEstoma();
        }

        // ==================== SIMULACIÓN FOTOSÍNTESIS ==================== 
        let simulacionActiva = false;
        let pasoActual = 0;
        let velocidad = 1;
        let animationId = null;

        const pasos = [
            {
                nombre: 'Paso 1: Absorción de Savia Bruta',
                descripcion: 'Las raíces absorben agua (H₂O) y sales minerales del suelo, formando la savia bruta que sube por el tallo.',
                analogia: 'El agua y los nutrientes son como los ingredientes crudos en una cocina solar.'
            },
            {
                nombre: 'Paso 2: Captura de Dióxido de Carbono',
                descripcion: 'Por los estomas de las hojas entra el dióxido de carbono (CO₂) de la atmósfera, que será usado en la reacción química.',
                analogia: 'El CO₂ es uno de los ingredientes principales que la hoja captura del aire.'
            },
            {
                nombre: 'Paso 3: Captura de Luz Solar',
                descripcion: 'La luz solar impacta directamente sobre los cloroplastos en las hojas, activando la clorofila y proporcionando energía para la fotosíntesis.',
                analogia: 'La luz solar es el fuego de la estufa que calienta y energiza la cocina.'
            },
            {
                nombre: 'Paso 4: Transformación Química en Cloroplastos',
                descripcion: 'Dentro de los cloroplastos, las moléculas de agua y CO₂ se reorganizan mediante una serie de reacciones químicas complejas (Ciclo de Calvin).',
                analogia: 'Es como si los chefs transformaran los ingredientes crudos en algo completamente nuevo.'
            },
            {
                nombre: 'Paso 5: Producción de Glucosa (Savia Elaborada)',
                descripcion: 'Se produce glucosa (C₆H₁₂O₆), un azúcar rico en energía que la planta usa para crecer, moverse y alimentar todas sus funciones.',
                analogia: 'La glucosa es el platillo final: nutritivo, energético y perfecto para alimentar la planta.'
            },
            {
                nombre: 'Paso 6: Liberación de Oxígeno',
                descripcion: 'Como resultado del proceso, se libera oxígeno (O₂) que sale por los estomas hacia la atmósfera, beneficiando toda la vida.',
                analogia: 'Es como si la cocina expulsara aire fresco que todos en el planeta pueden respirar.'
            }
        ];

        let parametros = {
            luz: 50,
            agua: 50,
            co2: 50
        };

        function actualizarLuz(valor) {
            parametros.luz = parseInt(valor);
            document.getElementById('valorLuz').textContent = valor + '%';
            actualizarEstadoPlanta();
        }

        function actualizarAgua(valor) {
            parametros.agua = parseInt(valor);
            document.getElementById('valorAgua').textContent = valor + '%';
            actualizarEstadoPlanta();
        }

        function actualizarCO2(valor) {
            parametros.co2 = parseInt(valor);
            document.getElementById('valorCO2').textContent = valor + '%';
            actualizarEstadoPlanta();
        }

        function actualizarEstadoPlanta() {
            const promedio = (parametros.luz + parametros.agua + parametros.co2) / 3;
            const estado = document.getElementById('estadoPlanta');
            
            if (parametros.agua < 20) {
                estado.textContent = '🍂 Marchita - Falta agua';
                estado.style.background = '#ff6b6b';
                estado.style.color = 'white';
            } else if (promedio < 30) {
                estado.textContent = '😐 Débil - Condiciones insuficientes';
                estado.style.background = '#ffd60a';
                estado.style.color = '#0d1b2a';
            } else if (promedio < 70) {
                estado.textContent = '✅ Estable - Condiciones normales';
                estado.style.background = 'var(--cian-energía)';
                estado.style.color = 'var(--verde-profundo)';
            } else {
                estado.textContent = '💪 Excelente - Máxima fotosíntesis';
                estado.style.background = 'var(--verde-lima)';
                estado.style.color = 'white';
            }
        }

        function iniciarFotosintesis() {
            simulacionActiva = true;
            pasoActual = 0;
            document.getElementById('btnIniciar').disabled = true;
            document.getElementById('btnPausar').disabled = false;
            animarFotosintesis();
        }

        function pausarFotosintesis() {
            simulacionActiva = false;
            document.getElementById('btnIniciar').disabled = false;
            document.getElementById('btnPausar').disabled = true;
            if (animationId) {
                cancelAnimationFrame(animationId);
            }
        }

        function reiniciarFotosintesis() {
            simulacionActiva = false;
            pasoActual = 0;
            document.getElementById('btnIniciar').disabled = false;
            document.getElementById('btnPausar').disabled = true;
            if (animationId) {
                cancelAnimationFrame(animationId);
            }
            dibujarCanvasFotosintesis();
            actualizarInfoPaso();
        }

        function animarFotosintesis() {
            if (!simulacionActiva) return;
            
            dibujarCanvasFotosintesis();
            
            pasoActual += 0.01 * (parametros.luz / 50);
            
            if (pasoActual >= pasos.length) {
                pasoActual = 0;
            }
            
            actualizarInfoPaso();
            animationId = requestAnimationFrame(animarFotosintesis);
        }

        function actualizarInfoPaso() {
            const paso = Math.floor(pasoActual);
            const pasoInfo = pasos[paso];
            document.getElementById('nombroPaso').textContent = pasoInfo.nombre;
            document.getElementById('descripcionPaso').textContent = pasoInfo.descripcion;
            document.getElementById('analogia').innerHTML = 
                '<strong>🔬 Analogía didáctica:</strong> ' + pasoInfo.analogia;
        }

        function dibujarCanvasFotosintesis() {
            const canvas = document.getElementById('canvasFotosintesis');
            const ctx = canvas.getContext('2d');
            
            canvas.width = canvas.offsetWidth;
            canvas.height = canvas.offsetHeight;
            
            // Fondo
            const gradiente = ctx.createLinearGradient(0, 0, 0, canvas.height);
            gradiente.addColorStop(0, 'rgba(100, 200, 255, 0.1)');
            gradiente.addColorStop(0.5, 'rgba(255, 255, 255, 0.05)');
            gradiente.addColorStop(1, 'rgba(139, 111, 71, 0.1)');
            ctx.fillStyle = gradiente;
            ctx.fillRect(0, 0, canvas.width, canvas.height);
            
            const pasoActualNum = Math.floor(pasoActual);
            const progreso = pasoActual - pasoActualNum;
            
            // Dibujar sol
            ctx.fillStyle = 'rgba(255, 214, 10, 0.8)';
            ctx.beginPath();
            ctx.arc(canvas.width - 60, 50, 40, 0, Math.PI * 2);
            ctx.fill();
            
            // Rayos solares
            if (pasoActualNum >= 2) {
                ctx.strokeStyle = 'rgba(255, 214, 10, ' + (0.3 + 0.3 * Math.sin(Date.now() / 200)) + ')';
                ctx.lineWidth = 2;
                for (let i = 0; i < 8; i++) {
                    const angle = (i / 8) * Math.PI * 2;
                    ctx.beginPath();
                    ctx.moveTo(canvas.width - 60, 50);
                    ctx.lineTo(canvas.width - 60 + Math.cos(angle) * 70, 50 + Math.sin(angle) * 70);
                    ctx.stroke();
                }
            }
            
            // Dibujar planta simplificada
            const plantX = 100;
            const plantY = canvas.height - 80;
            
            // Raíz
            ctx.strokeStyle = 'rgba(139, 111, 71, 0.6)';
            ctx.lineWidth = 4;
            ctx.beginPath();
            ctx.moveTo(plantX, plantY);
            ctx.bezierCurveTo(plantX - 30, plantY + 50, plantX - 20, plantY + 80, plantX - 40, plantY + 100);
            ctx.stroke();
            
            // Tallo
            ctx.strokeStyle = 'rgba(45, 106, 79, 0.7)';
            ctx.lineWidth = 6;
            ctx.beginPath();
            ctx.moveTo(plantX, plantY);
            ctx.lineTo(plantX, plantY - 150);
            ctx.stroke();
            
            // Hojas
            ctx.fillStyle = 'rgba(82, 183, 136, 0.7)';
            ctx.beginPath();
            ctx.ellipse(plantX - 40, plantY - 80, 30, 15, -Math.PI / 4, 0, Math.PI * 2);
            ctx.fill();
            
            ctx.beginPath();
            ctx.ellipse(plantX + 40, plantY - 80, 30, 15, Math.PI / 4, 0, Math.PI * 2);
            ctx.fill();
            
            // Animaciones según paso
            if (pasoActualNum === 0) {
                // Agua subiendo
                const alturaAgua = plantY - (150 * progreso);
                ctx.fillStyle = 'rgba(64, 224, 208, 0.6)';
                for (let i = 0; i < 5; i++) {
                    const offset = (progreso + i * 0.2) % 1;
                    ctx.beginPath();
                    ctx.arc(plantX, plantY - (150 * offset), 4, 0, Math.PI * 2);
                    ctx.fill();
                }
            }
            
            if (pasoActualNum === 1) {
                // CO2 entrando
                ctx.fillStyle = 'rgba(64, 224, 208, 0.5)';
                for (let i = 0; i < 8; i++) {
                    const angle = (Date.now() / 500 + i * Math.PI / 4) % (Math.PI * 2);
                    const x = plantX + Math.cos(angle) * 60;
                    const y = plantY - 80 + Math.sin(angle) * 40;
                    ctx.beginPath();
                    ctx.arc(x, y, 3, 0, Math.PI * 2);
                    ctx.fill();
                }
                ctx.fillStyle = 'rgba(64, 224, 208, 0.7)';
                ctx.font = '12px Arial';
                ctx.textAlign = 'center';
                ctx.fillText('CO₂', plantX + 70, plantY - 80);
            }
            
            if (pasoActualNum === 2) {
                // Rayos de luz
                ctx.strokeStyle = 'rgba(255, 214, 10, 0.6)';
                ctx.lineWidth = 3;
                for (let i = 0; i < 3; i++) {
                    ctx.beginPath();
                    ctx.moveTo(canvas.width - 60 - 40, 50);
                    ctx.lineTo(plantX + i * 30 - 30, plantY - 80 + (Math.sin(Date.now() / 200) * 10));
                    ctx.stroke();
                }
            }
            
            if (pasoActualNum === 3) {
                // Transformación en cloroplastos
                ctx.fillStyle = 'rgba(82, 183, 136, ' + (0.3 + 0.3 * Math.sin(Date.now() / 150)) + ')';
                ctx.beginPath();
                ctx.arc(plantX - 40, plantY - 80, 20, 0, Math.PI * 2);
                ctx.fill();
                ctx.beginPath();
                ctx.arc(plantX + 40, plantY - 80, 20, 0, Math.PI * 2);
                ctx.fill();
            }
            
            if (pasoActualNum === 4) {
                // Glucosa producida (dorada)
                ctx.fillStyle = 'rgba(255, 214, 10, 0.7)';
                for (let i = 0; i < 6; i++) {
                    const angle = (Date.now() / 300 + i * Math.PI / 3) % (Math.PI * 2);
                    const x = plantX + Math.cos(angle) * 40;
                    const y = plantY - 100 + Math.sin(angle) * 40;
                    ctx.beginPath();
                    ctx.arc(x, y, 5, 0, Math.PI * 2);
                    ctx.fill();
                }
                ctx.fillStyle = 'rgba(255, 214, 10, 0.8)';
                ctx.font = '12px Arial';
                ctx.textAlign = 'center';
                ctx.fillText('Glucosa', plantX, plantY - 130);
            }
            
            if (pasoActualNum === 5) {
                // Oxígeno liberado
                ctx.fillStyle = 'rgba(64, 224, 208, 0.5)';
                for (let i = 0; i < 10; i++) {
                    const angle = (Date.now() / 400 + i * Math.PI / 5) % (Math.PI * 2);
                    const distance = 50 + (progreso * 80);
                    const x = plantX + Math.cos(angle) * distance;
                    const y = plantY - 80 + Math.sin(angle) * distance - (progreso * 100);
                    ctx.beginPath();
                    ctx.arc(x, y, 4 - (progreso * 2), 0, Math.PI * 2);
                    ctx.fill();
                }
                ctx.fillStyle = 'rgba(64, 224, 208, 0.7)';
                ctx.font = '12px Arial';
                ctx.textAlign = 'center';
                ctx.fillText('O₂', plantX + 80, plantY - 150);
            }
        }

        // ==================== QUIZ ==================== 
        const preguntas = [
            {
                pregunta: '¿Qué gas absorben las plantas de la atmósfera para realizar la fotosíntesis?',
                opciones: ['Oxígeno (O₂)', 'Nitrógeno (N₂)', 'Dióxido de Carbono (CO₂)', 'Hidrógeno (H₂)'],
                respuestaCorrecta: 2
            },
            {
                pregunta: '¿Cuál es el principal pigmento encargado de capturar la luz solar y que le da el color verde a las hojas?',
                opciones: ['Carotenoide', 'Clorofila', 'Flavonoide', 'Antocianina'],
                respuestaCorrecta: 1
            },
            {
                pregunta: '¿Qué sustancia vital para los seres humanos liberan las plantas como resultado de la fotosíntesis?',
                opciones: ['Dióxido de Carbono', 'Oxígeno', 'Nitrógeno', 'Vapor de Agua'],
                respuestaCorrecta: 1
            },
            {
                pregunta: '¿Por medio de qué conductos o poros microscópicos intercambian gases las hojas?',
                opciones: ['Vasos xilemáticos', 'Estomas', 'Traqueidas', 'Células de guarda'],
                respuestaCorrecta: 1
            },
            {
                pregunta: '¿Cuál es el alimento (azúcar) rico en energía que la planta fabrica para sí misma?',
                opciones: ['Sacarosa', 'Fructosa', 'Glucosa', 'Maltosa'],
                respuestaCorrecta: 2
            }
        ];

        let quizActual = 0;
        let puntuacionQuiz = 0;

        function inicializarQuiz() {
            const contenedor = document.getElementById('contenedorPreguntas');
            contenedor.innerHTML = '';
            
            preguntas.forEach((preg, index) => {
                const divPregunta = document.createElement('div');
                divPregunta.className = 'pregunta-container' + (index === 0 ? '' : ' oculta');
                divPregunta.id = 'pregunta-' + index;
                
                let html = '<div class="pregunta-texto">' + preg.pregunta + '</div>';
                html += '<div class="opciones">';
                
                preg.opciones.forEach((opcion, opIndex) => {
                    html += '<div class="opcion" onclick="seleccionarOpcion(' + index + ', ' + opIndex + ')">' + opcion + '</div>';
                });
                
                html += '</div>';
                html += '<div class="retroalimentacion" id="retro-' + index + '"></div>';
                html += '<div class="botones-quiz">';
                
                if (index < preguntas.length - 1) {
                    html += '<button class="boton-quiz" onclick="siguientePregunta(' + index + ')" disabled id="btn-siguiente-' + index + '">Siguiente ▶</button>';
                } else {
                    html += '<button class="boton-quiz" onclick="finalizarQuiz()" disabled id="btn-siguiente-' + index + '">Finalizar Quiz ✓</button>';
                }
                
                html += '</div>';
                divPregunta.innerHTML = html;
                contenedor.appendChild(divPregunta);
            });
        }

        function seleccionarOpcion(indexPregunta, indexOpcion) {
            const contenedor = document.getElementById('pregunta-' + indexPregunta);
            const opciones = contenedor.querySelectorAll('.opcion');
            
            // Limpiar selecciones previas
            opciones.forEach(op => op.classList.remove('seleccionada', 'correcta', 'incorrecta'));
            
            const pregunta = preguntas[indexPregunta];
            const esCorrecta = indexOpcion === pregunta.respuestaCorrecta;
            
            if (esCorrecta) {
                opciones[indexOpcion].classList.add('correcta');
                puntuacionQuiz++;
                
                document.getElementById('retro-' + indexPregunta).textContent = 
                    '✅ ¡Correcto! ' + (indexPregunta === 0 ? 'Las plantas absorben CO₂ para producir su alimento.' :
                    indexPregunta === 1 ? 'La clorofila es el pigmento verde encargado de capturar la luz.' :
                    indexPregunta === 2 ? 'El oxígeno es el residuo de la fotosíntesis que todos respiramos.' :
                    indexPregunta === 3 ? 'Los estomas son las puertas microscópicas de intercambio gaseoso.' :
                    'La glucosa es el azúcar energético que produce la planta.');
                document.getElementById('retro-' + indexPregunta).classList.add('correcta');
            } else {
                opciones[indexOpcion].classList.add('incorrecta');
                opciones[pregunta.respuestaCorrecta].classList.add('correcta');
                
                document.getElementById('retro-' + indexPregunta).textContent = 
                    '❌ Incorrecto. La respuesta correcta es: ' + pregunta.opciones[pregunta.respuestaCorrecta];
                document.getElementById('retro-' + indexPregunta).classList.add('incorrecta');
            }
            
            document.getElementById('btn-siguiente-' + indexPregunta).disabled = false;
        }

        function siguientePregunta(indexActual) {
            document.getElementById('pregunta-' + indexActual).classList.add('oculta');
            document.getElementById('pregunta-' + (indexActual + 1)).classList.remove('oculta');
            document.getElementById('preguntaActual').textContent = 'Pregunta ' + (indexActual + 2);
        }

        function finalizarQuiz() {
            document.getElementById('contenedorPreguntas').style.display = 'none';
            document.getElementById('resultadosFinales').classList.add('mostrar');
            document.getElementById('puntuacionFinal').textContent = puntuacionQuiz + '/5';
            
            let mensaje = '';
            if (puntuacionQuiz === 5) {
                mensaje = '🏆 ¡Puntuación perfecta! Eres un experto en fotosíntesis. ¡Excelente trabajo, científico!';
            } else if (puntuacionQuiz >= 4) {
                mensaje = '⭐ ¡Muy bien! Dominas los conceptos principales de la fotosíntesis.';
            } else if (puntuacionQuiz >= 3) {
                mensaje = '👍 Buen trabajo. Repasa los conceptos para mejorar aún más.';
            } else {
                mensaje = '💡 Revisa los conceptos y vuelve a intentarlo. ¡Cada intento te hace más fuerte!';
            }
            
            document.getElementById('mensajeFinal').textContent = mensaje;
        }

        function reiniciarQuiz() {
            quizActual = 0;
            puntuacionQuiz = 0;
            document.getElementById('contenedorPreguntas').style.display = 'block';
            document.getElementById('resultadosFinales').classList.remove('mostrar');
            document.getElementById('preguntaActual').textContent = 'Pregunta 1';
            inicializarQuiz();
        }

        // ==================== FUNCIONES DE UTILIDAD ==================== 
        function desplazarASimulador() {
            document.getElementById('simuladorPlanta').scrollIntoView({ behavior: 'smooth' });
        }

        function slideDown(event) {
            event.animate([
                { transform: 'translateY(-20px)', opacity: 0 },
                { transform: 'translateY(0)', opacity: 1 }
            ], {
                duration: 800,
                easing: 'ease-out'
            });
        }

        // ==================== INICIALIZACIÓN ==================== 
        document.addEventListener('DOMContentLoaded', function() {
            generarParticulas();
            inicializarEstoma();
            dibujarCanvasFotosintesis();
            inicializarQuiz();
            actualizarEstadoPlanta();
            actualizarInfoPaso();
            
            // Año automático en créditos
            document.getElementById('anio').value = new Date().getFullYear();
        });

        // Actualizar año automáticamente si no hay valor
        window.addEventListener('load', function() {
            if (!document.getElementById('anio').value) {
                document.getElementById('anio').value = new Date().getFullYear();
            }
        });
    </script>
</body>
</html>
