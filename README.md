# Ex09 Event Registration Web Application
## Date:7/12/26

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
index.js

import React from "react";
import image1 from "./image-1.png";
import logo1 from "./logo-1.png";

export const AndroidMedium = () => {
  return (
    <div className="bg-white w-full min-w-[650px] min-h-[960px] relative">
      <img
        className="absolute top-0 left-0 w-[650px] h-[960px] aspect-[0.67] object-cover"
        alt="Image"
        src={image1}
      />

      <img
        className="absolute top-[34px] left-2.5 w-[640px] h-24 aspect-[6.65] object-cover"
        alt="Logo"
        src={logo1}
      />

      <div className="top-[393px] h-14 absolute left-[201px] w-[249px] bg-[#435ead]" />

      <div className="top-[480px] h-[57px] absolute left-[201px] w-[249px] bg-[#435ead]" />

      <div className="absolute top-[399px] left-[257px] [font-family:'Autour_One-Regular',Helvetica] font-normal text-white text-[40px] tracking-[0] leading-[normal]">
        LOGIN
      </div>
      
      <div className="absolute top-[480px] left-[225px] [font-family:'Autour_One-Regular',Helvetica] font-normal text-white text-[40px] tracking-[0] leading-[normal]">
        REGISTER
      </div>

      <div className="absolute top-[292px] left-[129px] w-[403px] [font-family:'Faster_One-Regular',Helvetica] font-normal text-[#203f98] text-5xl tracking-[0] leading-[normal]">
        HOSTEL FEST
      </div>
    </div>
  );
};

tailwind.config.js

/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ["./src//*.{html,js,ts,jsx,tsx}"],
  theme: {
    extend: {},
  },
  plugins: [],
};

tailwind.css   

@tailwind components;
@tailwind utilities;

@layer components {
  .all-\[unset\] {
    all: unset;
  }
}

:root {
  --animate-spin: spin 1s linear infinite;
}

.animate-fade-in {
  animation: fade-in 1s var(--animation-delay, 0s) ease forwards;
}

.animate-fade-up {
  animation: fade-up 1s var(--animation-delay, 0s) ease forwards;
}

.animate-marquee {
  animation: marquee var(--duration) infinite linear;
}

.animate-marquee-vertical {
  animation: marquee-vertical var(--duration) linear infinite;
}

.animate-shimmer {
  animation: shimmer 8s infinite;
}

.animate-spin {
  animation: var(--animate-spin);
}
tailwind.css    @tailwind components;
@tailwind utilities;

@layer components {
  .all-\[unset\] {
    all: unset;
  }
}

:root {
  --animate-spin: spin 1s linear infinite;
}

.animate-fade-in {
  animation: fade-in 1s var(--animation-delay, 0s) ease forwards;
}

.animate-fade-up {
  animation: fade-up 1s var(--animation-delay, 0s) ease forwards;
}

.animate-marquee {
  animation: marquee var(--duration) infinite linear;
}

.animate-marquee-vertical {
  animation: marquee-vertical var(--duration) linear infinite;
}

.animate-shimmer {
  animation: shimmer 8s infinite;
}

.animate-spin {
  animation: var(--animate-spin);
}
@keyframes spin {
  to {
    transform: rotate(1turn);
  }
}

@keyframes image-glow {
  0% {
    opacity: 0;
    animation-timing-function: cubic-bezier(0.74, 0.25, 0.76, 1);
  }

  10% {
    opacity: 0.7;
    animation-timing-function: cubic-bezier(0.12, 0.01, 0.08, 0.99);
  }

  to {
    opacity: 0.4;
  }
}

@keyframes fade-in {
  0% {
    opacity: 0;
    transform: translateY(-10px);
  }

  to {
    opacity: 1;
    transform: none;
  }
}

@keyframes fade-up {
  0% {
    opacity: 0;
   transform: translateY(20px);
  }

  to {
    opacity: 1;
    transform: none;
  }
}

@keyframes shimmer {
  0%,
  90%,
  to {
    background-position: calc(-100% - var(--shimmer-width)) 0;
  }

  30%,
  60% {
    background-position: calc(100% + var(--shimmer-width)) 0;
  }
}

@keyframes marquee {
  0% {
    transform: translate(0);
  }

  to {
    transform: translateX(calc(-100% - var(--gap)));
  }
}

@keyframes marquee-vertical {
  0% {
    transform: translateY(0);
  }
to {
    transform: translateY(calc(-100% - var(--gap)));
  }
}

import React from "react";
import image2 from "./image-2.png";

export const AndroidMedium = () => {
  return (
    <div className="bg-white w-full min-w-[642px] min-h-[960px] relative">
      <img
        className="absolute top-0 left-0 w-[642px] h-[960px] aspect-[0.67] object-cover"
        alt="Image"
        src={image2}
      />

      <div className="absolute top-[79px] left-[202px] [font-family:'Architects_Daughter-Regular',Helvetica] font-normal text-white text-[64px] tracking-[0] leading-[normal]">
        EVENTS
      </div>

      <p className="absolute top-[264px] left-[91px] [font-family:'Bakbak_One-Regular',Helvetica] font-normal text-white text-4xl tracking-[0] leading-[normal]">
        &gt; MEHANDI
        <br />
        &gt; CHESS
        <br />
        &gt; BADMINTON
        <br />
        &gt; DIGITAL ART
        <br />
        &gt; DRAWING
        <br />
        &gt; COOKING WITHOUT FIRE
        <br />
        &gt; CARROM
        <br />
        &gt; ATHELETICS
      </p>
    </div>
  );
};

tailwind.config.js

/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ["./src//*.{html,js,ts,jsx,tsx}"],
  theme: {
    extend: {},
  },
  plugins: [],
};

tailwind.css

@tailwind components;
@tailwind utilities;

@layer components {
  .all-\[unset\] {
    all: unset;
  }
}

:root {
  --animate-spin: spin 1s linear infinite;
}

.animate-fade-in {
  animation: fade-in 1s var(--animation-delay, 0s) ease forwards;
}

.animate-fade-up {
  animation: fade-up 1s var(--animation-delay, 0s) ease forwards;
}

.animate-marquee {
  animation: marquee var(--duration) infinite linear;
}

.animate-marquee-vertical {
  animation: marquee-vertical var(--duration) linear infinite;
}

.animate-shimmer {
  animation: shimmer 8s infinite;
}

.animate-spin {
  animation: var(--animate-spin);
}

@keyframes spin {
  to {
    transform: rotate(1turn);
  }
}

@keyframes image-glow {
  0% {
    opacity: 0;
    animation-timing-function: cubic-bezier(0.74, 0.25, 0.76, 1);
  }

  10% {
    opacity: 0.7;
    animation-timing-function: cubic-bezier(0.12, 0.01, 0.08, 0.99);
  }

  to {
    opacity: 0.4;
  }
}

@keyframes fade-in {
  0% {
    opacity: 0;
    transform: translateY(-10px);
  }

  to {
    opacity: 1;
    transform: none;
  }
}

@keyframes fade-up {
  0% {
    opacity: 0;
    transform: translateY(20px);
  }

  to {
    opacity: 1;
    transform: none;
  }
}

@keyframes shimmer {
  0%,
  90%,
  to {
    background-position: calc(-100% - var(--shimmer-width)) 0;
  }

  30%,
  60% {
    background-position: calc(100% + var(--shimmer-width)) 0;
  }
}

@keyframes marquee {
  0% {
    transform: translate(0);
  }

  to {
    transform: translateX(calc(-100% - var(--gap)));
  }
}

@keyframes marquee-vertical {
  0% {
    transform: translateY(0);
  }

  to {
    transform: translateY(calc(-100% - var(--gap)));
  }
}

index.jsx

import React from "react";
import image3 from "./image-3.png";

export const AndroidMedium = () => {
  return (
    <div className="bg-white w-full min-w-[623px] min-h-[960px] relative">
      <img
        className="absolute top-0 left-0 w-[623px] h-[960px] aspect-[0.67] object-cover"
        alt="Image"
        src={image3}
      />

      <div className="absolute top-[108px] left-[35px] [font-family:'Averia_Libre-Regular',Helvetica] font-normal text-white text-[40px] tracking-[0] leading-[normal] whitespace-nowrap">
        EVENT REGISTERATION FORM
      </div>

      <div className="absolute top-[239px] left-[89px] w-[378px] h-[57px] bg-white" />

      <div className="absolute top-[323px] left-[89px] w-[378px] h-[58px] bg-white" />

      <div className="absolute top-[408px] left-[89px] w-[180px] h-[65px] bg-white" />

      <div className="absolute top-[408px] left-[287px] w-[180px] h-[65px] bg-white" />

      <div className="absolute top-[500px] left-[91px] w-[376px] h-[66px] bg-white" />

      <div className="absolute top-[598px] left-[91px] w-[376px] h-[60px] bg-white" />

      <div className="absolute top-[248px] left-[105px] [font-family:'Averia_Libre-Regular',Helvetica] font-normal text-[#2b49a0] text-4xl tracking-[0] leading-[normal] whitespace-nowrap">
        FULL NAME
      </div>

      <div className="absolute top-[330px] left-[103px] [font-family:'Averia_Libre-Regular',Helvetica] font-normal text-[#203f98] text-4xl tracking-[0] leading-[normal] whitespace-nowrap">
        REGISTERATION NO
      </div>

      <div className="absolute top-[420px] left-[103px] [font-family:'Averia_Libre-Regular',Helvetica] font-normal text-[#2b49a0] text-4xl tracking-[0] leading-[normal] whitespace-nowrap">
        GENDER
      </div>

      <div className="absolute top-[419px] left-[299px] [font-family:'Averia_Libre-Regular',Helvetica] font-normal text-[#203f98] text-4xl tracking-[0] leading-[normal] whitespace-nowrap">
        AGE
      </div>

      <div className="absolute top-[508px] left-[103px] [font-family:'Averia_Libre-Regular',Helvetica] font-normal text-[#203f98] text-4xl tracking-[0] leading-[normal] whitespace-nowrap">
        MAIL ID
      </div>

      <div className="absolute top-[611px] left-[103px] [font-family:'Averia_Libre-Regular',Helvetica] font-normal text-[#2b49a0] text-4xl tracking-[0] leading-[normal] whitespace-nowrap">
        EVENT TO REGISTER
      </div>

      <div className="absolute top-[731px] left-[153px] w-[253px] h-[61px] bg-[#435ead]" />

      <div className="absolute top-[742px] left-[185px] [font-family:'Archivo_Black-Regular',Helvetica] font-normal text-white text-4xl tracking-[0] leading-[normal] whitespace-nowrap">
        REGISTER
      </div>

      <div className="absolute top-[904px] left-[185px] [font-family:'Faustina-Regular',Helvetica] font-normal text-white text-4xl tracking-[0] leading-[normal]">
        BY LEKHASHRI E(25008477)
      </div>
    </div>
  );
};

tailwind.config.js

/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ["./src//*.{html,js,ts,jsx,tsx}"],
  theme: {
    extend: {},
  },
  plugins: [],
};

tailwind.css

@tailwind components;
@tailwind utilities;

@layer components {
  .all-\[unset\] {
    all: unset;
  }
}

:root {
  --animate-spin: spin 1s linear infinite;
}

.animate-fade-in {
  animation: fade-in 1s var(--animation-delay, 0s) ease forwards;
}

.animate-fade-up {
  animation: fade-up 1s var(--animation-delay, 0s) ease forwards;
}

.animate-marquee {
  animation: marquee var(--duration) infinite linear;
}

.animate-marquee-vertical {
  animation: marquee-vertical var(--duration) linear infinite;
}

.animate-shimmer {
  animation: shimmer 8s infinite;
}

.animate-spin {
  animation: var(--animate-spin);
}

@keyframes spin {
  to {
    transform: rotate(1turn);
  }
}

@keyframes image-glow {
  0% {
    opacity: 0;
    animation-timing-function: cubic-bezier(0.74, 0.25, 0.76, 1);
  }

  10% {
    opacity: 0.7;
    animation-timing-function: cubic-bezier(0.12, 0.01, 0.08, 0.99);
  }

  to {
    opacity: 0.4;
  }
}

@keyframes fade-in {
  0% {
    opacity: 0;
    transform: translateY(-10px);
  }

  to {
    opacity: 1;
    transform: none;
  }
}

@keyframes fade-up {
  0% {
    opacity: 0;
    transform: translateY(20px);
  }

  to {
    opacity: 1;
    transform: none;
  }
}

@keyframes shimmer {
  0%,
  90%,
  to {
    background-position: calc(-100% - var(--shimmer-width)) 0;
  }

  30%,
  60% {
    background-position: calc(100% + var(--shimmer-width)) 0;
  }
}

@keyframes marquee {
  0% {
    transform: translate(0);
  }

  to {
    transform: translateX(calc(-100% - var(--gap)));
  }
}

@keyframes marquee-vertical {
  0% {
    transform: translateY(0);
  }

  to {
    transform: translateY(calc(-100% - var(--gap)));
  }
}
```
## OUTPUT:
<img width="1058" height="616" alt="image" src="https://github.com/user-attachments/assets/04fbedac-0a3e-40ca-9a33-cd0213342f0b" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
