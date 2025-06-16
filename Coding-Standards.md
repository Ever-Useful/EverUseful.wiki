## TypeScript Standards

### Type Definitions
```typescript
// Good
interface User {
  id: string;
  name: string;
  email: string;
  role: UserRole;
}

// Bad
type User = {
  id: string;
  name: string;
  email: string;
  role: string;
}
```

### Naming Conventions
- **Files**: PascalCase for components, camelCase for utilities
  - `UserProfile.tsx`
  - `formatDate.ts`

- **Components**: PascalCase
  - `UserProfile`
  - `NavigationBar`

- **Functions**: camelCase
  - `getUserData`
  - `handleSubmit`

- **Variables**: camelCase
  - `userData`
  - `isLoading`

- **Constants**: UPPER_SNAKE_CASE
  - `MAX_RETRY_COUNT`
  - `API_BASE_URL`

### Component Structure
```typescript
// Good
import React from 'react';
import { User } from '../types';

interface UserProfileProps {
  user: User;
  onUpdate: (user: User) => void;
}

export const UserProfile: React.FC<UserProfileProps> = ({ user, onUpdate }) => {
  // Component logic
  return (
    // JSX
  );
};
```

### Error Handling
```typescript
// Good
try {
  const data = await fetchData();
  return data;
} catch (error) {
  if (error instanceof ApiError) {
    handleApiError(error);
  } else {
    handleGenericError(error);
  }
}
```

## React Best Practices

### Hooks
- Use custom hooks for reusable logic
- Follow hooks naming convention (use prefix)
- Implement proper cleanup in useEffect

### Props
- Use TypeScript interfaces for props
- Destructure props in function parameters
- Use default props when appropriate

### State Management
- Use useState for local state
- Use useReducer for complex state
- Use Context for global state

## CSS/Styling Standards

### Tailwind CSS
- Use utility classes consistently
- Create custom components for repeated patterns
- Follow mobile-first approach

### CSS Modules
- Use camelCase for class names
- Keep styles scoped to components
- Use BEM naming convention when needed

## Testing Standards

### Unit Tests
```typescript
describe('UserProfile', () => {
  it('should render user information', () => {
    // Test implementation
  });

  it('should handle user updates', () => {
    // Test implementation
  });
});
```

### Integration Tests
- Test component interactions
- Test API integrations
- Test user flows

## Documentation Standards

### Code Comments
```typescript
/**
 * Fetches user data from the API
 * @param userId - The ID of the user to fetch
 * @returns Promise<User>
 * @throws {ApiError} If the API request fails
 */
async function fetchUser(userId: string): Promise<User> {
  // Implementation
}
```

### README Files
- Include setup instructions
- Document dependencies
- Provide usage examples