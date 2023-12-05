# About Material UI 
Material UI is an open-source React component library that implements Google's Material Design.
It includes a comprehensive collection of prebuilt components that are ready for use in production right out of the box.
Material UI is beautiful by design and features a suite of customization options that make it easy to implement your own custom design system on top of our components.

# Setup
## 1. Install Material-UI
npm install @mui/material @emotion/react @emotion/styled

## 2. Install Icons (Optional)
npm install @mui/icons-material

## 3. Use Material-UI Components
After installing Material-UI, you can start using its components in your React components. Here's a simple example:

import React from 'react';
import Button from '@mui/material/Button';

function App() {
  return (
    <div>
      <Button variant="contained" color="primary">
        Hello World
      </Button>
    </div>
  );
}

export default App;

