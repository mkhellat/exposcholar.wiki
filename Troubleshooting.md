# Troubleshooting

This page covers common issues and their solutions when working with ExpoScholar.

## Installation Issues

### Python Version Mismatch

**Problem:** Python version is too old or wrong version detected

**Solution:**
```bash
python3 --version  # Check current version
# Install Python 3.11+ if needed
# On Debian/Ubuntu:
sudo apt install python3.11 python3.11-venv python3.11-dev
```

### Flutter Not Found

**Problem:** `flutter` command not found

**Solution:**
1. Verify Flutter is installed: `which flutter`
2. Add Flutter to PATH:
```bash
export PATH="$PATH:/path/to/flutter/bin"
# Add to ~/.bashrc or ~/.zshrc for persistence
```

### Android SDK Not Found

**Problem:** Android SDK path not configured

**Solution:**
```bash
export ANDROID_HOME=/path/to/android/sdk
export PATH="$PATH:$ANDROID_HOME/tools:$ANDROID_HOME/platform-tools"
# Add to ~/.bashrc or ~/.zshrc
```

### Java Version Issues

**Problem:** Wrong Java version or Java not found

**Solution:**
```bash
# Check current version
java -version

# Install OpenJDK 17
# Debian/Ubuntu:
sudo apt install openjdk-17-jdk

# macOS (Homebrew):
brew install openjdk@17

# Set JAVA_HOME
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
```

## Development Issues

### Server Won't Start

**Problem:** Django server fails to start

**Solutions:**

1. **Check Database Migrations:**
```bash
cd server
python manage.py migrate
```

2. **Verify Settings:**
```bash
python manage.py check
python manage.py check --deploy
```

3. **Check for Port Conflicts:**
```bash
# Check if port 8000 is in use
lsof -i :8000
# Use different port if needed
python manage.py runserver 8001
```

4. **Check Logs:**
```bash
# View server logs
tail -f server/logs/*.log
```

### Mobile Build Fails

**Problem:** Flutter build errors

**Solutions:**

1. **Clean and Rebuild:**
```bash
cd mobile
flutter clean
flutter pub get
flutter build apk
```

2. **Check Flutter Doctor:**
```bash
flutter doctor -v
# Fix any issues reported
```

3. **Verify Android SDK:**
```bash
flutter doctor --android-licenses
```

4. **Check Gradle:**
```bash
cd mobile/android
./gradlew clean
```

### Synchronization Not Working

**Problem:** Mobile app not syncing with server

**Solutions:**

1. **Verify Server Endpoint:**
   - Check server URL in app settings
   - Ensure server is running and accessible
   - Test with: `curl http://localhost:8000/api/`

2. **Check Network Connectivity:**
   - Verify device has network access
   - Check firewall settings
   - Test with browser or curl

3. **Review Sync Logs:**
   - Check mobile app diagnostics
   - Review server logs for errors
   - Check for authentication issues

4. **Reset Sync State:**
   - Clear app data (if needed)
   - Re-authenticate
   - Force sync from app settings

## Deployment Issues

### Docker Build Fails

**Problem:** Docker image build errors

**Solutions:**

1. **Check Dockerfile Syntax:**
```bash
docker build -t exposcholar-server .
```

2. **Verify Base Image:**
   - Ensure base images are available
   - Check Docker Hub connectivity

3. **Review Build Logs:**
   - Check for specific error messages
   - Verify all dependencies are available

### Kubernetes Deployment Fails

**Problem:** Pods not starting or crashing

**Solutions:**

1. **Check Pod Status:**
```bash
kubectl get pods
kubectl describe pod <pod-name>
```

2. **View Pod Logs:**
```bash
kubectl logs <pod-name>
kubectl logs -f <pod-name>  # Follow logs
```

3. **Check Resource Quotas:**
```bash
kubectl describe quota
kubectl get resourcequota
```

4. **Verify Image Pull:**
```bash
kubectl describe pod <pod-name> | grep -i image
# Check image pull secrets if using private registry
```

5. **Check ConfigMaps and Secrets:**
```bash
kubectl get configmap
kubectl get secrets
kubectl describe configmap <name>
```

### Database Connection Issues

**Problem:** Cannot connect to database

**Solutions:**

1. **Verify Database is Running:**
```bash
# For Docker:
docker ps | grep postgres

# For Kubernetes:
kubectl get pods | grep postgres
```

2. **Check Connection String:**
   - Verify `DATABASE_URL` environment variable
   - Check credentials
   - Test connection manually

3. **Review Database Logs:**
```bash
# Docker:
docker logs <postgres-container>

# Kubernetes:
kubectl logs <postgres-pod>
```

## Testing Issues

### Tests Failing

**Problem:** Test suite failures

**Solutions:**

1. **Run Tests Individually:**
```bash
# Server:
python manage.py test apps.accounts.tests.TestClass.test_method

# Mobile:
flutter test test/unit/providers/sync_provider_test.dart
```

2. **Check Test Database:**
```bash
# Server tests use separate test database
# Ensure migrations are up to date
python manage.py migrate
```

3. **Flutter WebSocket Exception:**
   - This is a known issue with Flutter test harness
   - Rerun tests if this occurs
   - Does not indicate application problem

### Coverage Not Generating

**Problem:** Coverage reports not created

**Solutions:**

1. **Install Coverage Tools:**
```bash
# Server:
pip install coverage

# Mobile:
# Coverage is built into Flutter
```

2. **Run with Coverage:**
```bash
# Server:
coverage run --source='.' manage.py test
coverage report

# Mobile:
flutter test --coverage
```

## Performance Issues

### Slow Server Response

**Solutions:**

1. **Check Database Queries:**
```bash
python manage.py shell
# Use Django Debug Toolbar in development
```

2. **Enable Caching:**
   - Configure Redis cache
   - Use cache decorators
   - Cache frequently accessed data

3. **Optimize Queries:**
   - Use `select_related()` and `prefetch_related()`
   - Add database indexes
   - Review slow query log

### Mobile App Slow

**Solutions:**

1. **Profile Performance:**
```bash
flutter run --profile
# Use Flutter DevTools profiler
```

2. **Optimize Images:**
   - Compress images before upload
   - Use appropriate image sizes
   - Implement lazy loading

3. **Review Widget Tree:**
   - Use const constructors
   - Minimize rebuilds
   - Optimize list rendering

## Getting Help

### Diagnostic Commands

**System Validation:**
```bash
./setup check
```

**Server Diagnostics:**
```bash
cd server
python manage.py check --deploy
python manage.py validate_templates
python manage.py dbshell
```

**Mobile Diagnostics:**
```bash
cd mobile
flutter doctor -v
flutter analyze
flutter pub outdated
```

**Infrastructure Diagnostics:**
```bash
# Docker:
docker ps
docker logs <container>

# Kubernetes:
kubectl get all
kubectl describe <resource> <name>
kubectl logs <pod-name>
```

### Reporting Issues

When reporting issues, include:

1. **System Information:**
   - Operating system and version
   - Python version
   - Flutter version
   - Docker/Kubernetes versions (if applicable)

2. **Steps to Reproduce:**
   - Clear step-by-step instructions
   - Commands run
   - Expected vs. actual behavior

3. **Error Messages:**
   - Full error output
   - Stack traces
   - Log files

4. **Environment:**
   - Development or production
   - Configuration files (sanitized)
   - Environment variables (sanitized)

## Related Pages

- [[Installation]] - Installation instructions
- [[Development]] - Development workflows
- [[Deployment]] - Deployment guides

