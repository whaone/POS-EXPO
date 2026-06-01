# Contributing to POS EXPO

Terimakasih telah tertarik untuk berkontribusi ke POS EXPO! Kami menghargai setiap kontribusi, baik itu bug reports, feature requests, atau pull requests.

## Code of Conduct

Proyek ini memiliki Code of Conduct yang kami harapkan para kontributor untuk mempatuhinya. Silakan baca [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Getting Started

### Prerequisites
- Node.js 18+
- Docker & Docker Compose
- Git

### Setting up Development Environment

```bash
# Clone repository
git clone https://github.com/whaone/POS-EXPO.git
cd POS-EXPO

# Create feature branch
git checkout -b feature/your-feature-name

# Install dependencies
npm install

# Start development environment
docker-compose -f docker-compose.yml up -d

# Run tests
npm test
```

## Development Workflow

### 1. Create a Branch

Buat branch baru untuk setiap feature atau bug fix:

```bash
git checkout -b feature/add-amazing-feature
# atau
git checkout -b fix/resolve-critical-bug
```

**Branch naming convention:**
- `feature/description` - Fitur baru
- `fix/description` - Bug fix
- `docs/description` - Dokumentasi
- `refactor/description` - Refactoring code
- `test/description` - Test improvements

### 2. Make Changes

- Follow the code style guide (lihat di bawah)
- Write tests untuk fitur baru
- Update dokumentasi jika diperlukan
- Commit dengan pesan yang jelas dan deskriptif

### 3. Commit Messages

Gunakan conventional commits format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Type:**
- `feat:` Fitur baru
- `fix:` Bug fix
- `docs:` Dokumentasi
- `style:` Formatting, missing semicolons, dll
- `refactor:` Refactoring code tanpa fitur baru
- `test:` Menambah atau update tests
- `chore:` Build process, dependencies, dll

**Example:**
```
feat(pos-service): add parking transaction feature

Implement transaction parking functionality that allows
cashiers to temporarily hold customer transactions
while serving other customers.

Closes #123
```

### 4. Push & Create Pull Request

```bash
# Push ke fork Anda
git push origin feature/your-feature-name

# Buat PR melalui GitHub UI
```

**Pull Request checklist:**
- [ ] Title jelas dan deskriptif
- [ ] Description menjelaskan apa yang diubah dan mengapa
- [ ] Tests ditambahkan/updated
- [ ] Dokumentasi updated
- [ ] No breaking changes (atau explained dalam PR)
- [ ] All CI checks passed

## Code Style Guide

### JavaScript/TypeScript

```bash
# Install ESLint & Prettier
npm install --save-dev eslint prettier eslint-config-prettier

# Format code
npm run format

# Lint code
npm run lint
```

**Style rules:**
- Use 2 spaces untuk indentation
- Use semicolons
- Use single quotes untuk strings
- Max line length: 100 characters
- Use async/await daripada .then()
- Use const/let, hindari var

### Example:
```javascript
// Good
const getUserById = async (userId) => {
  try {
    const user = await db.users.findById(userId);
    return user;
  } catch (error) {
    logger.error('Error fetching user', error);
    throw new Error('Failed to fetch user');
  }
};

// Bad
var getUser = function(userId) {
  return db.users.findById(userId).then(function(user) {
    return user;
  });
};
```

## Testing

Semua code harus memiliki tests. Gunakan Jest untuk unit tests.

```bash
# Run tests
npm test

# Run tests dengan coverage
npm test -- --coverage

# Run specific test file
npm test -- tests/features/transaction.test.js
```

**Test structure:**
```javascript
describe('Transaction Service', () => {
  describe('createTransaction', () => {
    it('should create a new transaction with valid data', async () => {
      // Arrange
      const transactionData = { /* ... */ };
      
      // Act
      const result = await transactionService.create(transactionData);
      
      // Assert
      expect(result).toHaveProperty('id');
      expect(result.status).toBe('pending');
    });

    it('should throw error for invalid data', async () => {
      const invalidData = { /* ... */ };
      await expect(
        transactionService.create(invalidData)
      ).rejects.toThrow('Invalid transaction data');
    });
  });
});
```

## Documentation

Update dokumentasi untuk setiap perubahan:

1. **API Documentation** - Update `docs/API_SPECIFICATION.md`
2. **Architecture** - Update `docs/ARCHITECTURE.md` jika ada perubahan struktur
3. **Database** - Update `docs/DATABASE_SCHEMA.md` jika ada perubahan schema
4. **README** - Update `README.md` jika ada perubahan setup atau features

## Reporting Bugs

Jika Anda menemukan bug, silakan buat GitHub Issue dengan informasi:

1. **Title**: Deskripsi singkat bug
2. **Description**: Penjelasan detail tentang bug
3. **Steps to Reproduce**: Langkah-langkah untuk mereproduksi
4. **Expected Behavior**: Apa yang seharusnya terjadi
5. **Actual Behavior**: Apa yang sebenarnya terjadi
6. **Screenshots**: Jika relevan
7. **Environment**: OS, Node version, dll

## Feature Requests

Untuk feature requests, silakan buat GitHub Issue dengan label `enhancement`:

1. **Title**: Deskripsi singkat fitur
2. **Description**: Penjelasan detail tentang fitur yang diinginkan
3. **Motivation**: Mengapa fitur ini dibutuhkan
4. **Proposed Solution**: Bagaimana fitur ini bisa diimplementasikan
5. **Additional Context**: Konteks tambahan

## Review Process

1. Maintainer akan review PR Anda
2. Feedback akan diberikan jika ada perubahan yang dibutuhkan
3. Sekali diapprove, PR akan di-merge
4. Kontribusi Anda akan diapresiasi di CHANGELOG

## Community

- **Discord**: [Join our community](https://discord.gg/pos-expo)
- **Discussions**: [GitHub Discussions](https://github.com/whaone/POS-EXPO/discussions)
- **Issues**: [GitHub Issues](https://github.com/whaone/POS-EXPO/issues)

## Questions?

Tidak ragu untuk bertanya! Anda bisa:
- Buat GitHub Discussion
- Join Discord server kami
- Email: dev@pos-expo.io

Terimakasih telah berkontribusi! 🚀
