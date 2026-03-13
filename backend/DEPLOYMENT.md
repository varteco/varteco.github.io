# Deployment Guide

## Development Environment

### Prerequisites
- Node.js v14+
- MongoDB (local or cloud)
- npm or yarn

### Setup
1. Install dependencies:
   ```bash
   npm install
   ```

2. Configure `.env`:
   ```env
   MONGODB_URI=mongodb://localhost:27017/aisha_beauty
   NODE_ENV=development
   PORT=5000
   CORS_ORIGIN=http://localhost:3000
   ```

3. Start MongoDB:
   ```bash
   mongod
   ```

4. Start server:
   ```bash
   npm run dev
   ```

5. Seed data (optional):
   ```bash
   node seed.js
   ```

---

## Production Deployment

### Environment Variables
Set these in production:
```env
MONGODB_URI=<production-mongodb-url>
NODE_ENV=production
PORT=5000
CORS_ORIGIN=<your-frontend-domain>
```

### MongoDB Atlas (Cloud)
1. Create account at mongodb.com/cloud/atlas
2. Create cluster
3. Get connection string
4. Update MONGODB_URI in .env

### Deployment Platforms

#### Heroku
```bash
# 1. Install Heroku CLI
# 2. Login
heroku login

# 3. Create app
heroku create aisha-beauty-api

# 4. Set environment variables
heroku config:set MONGODB_URI=<your-mongodb-uri>
heroku config:set CORS_ORIGIN=<your-frontend-url>

# 5. Deploy
git push heroku main
```

#### Railway
1. Connect GitHub repository
2. Add MongoDB service
3. Set environment variables
4. Deploy

#### AWS/DigitalOcean
1. Deploy as Node.js application
2. Use PM2 for process management:
   ```bash
   npm install -g pm2
   pm2 start server.js
   pm2 save
   ```

### Production Checklist
- [ ] Set NODE_ENV=production
- [ ] Use production MongoDB URI
- [ ] Update CORS_ORIGIN to production domain
- [ ] Add error logging (e.g., Sentry)
- [ ] Enable HTTPS
- [ ] Set up API rate limiting
- [ ] Add request validation
- [ ] Implement authentication (JWT)
- [ ] Configure database backups
- [ ] Set up monitoring/alerting

### Security
- Add authentication middleware
- Validate all inputs
- Use HTTPS only
- Set secure CORS headers
- Add rate limiting
- Implement API key authentication
- Keep dependencies updated

### Monitoring
Monitor these in production:
- Request latency
- Error rates
- Database connection health
- MongoDB disk usage
- Server CPU/Memory

### Database Backups
Configure automatic MongoDB backups:
- Atlas automatic backups
- Or manual backup scripts
- Test restore procedures

---

## Scaling Considerations

### As Traffic Grows
1. **Database**: Switch to MongoDB Atlas with automatic scaling
2. **Caching**: Add Redis for frequently accessed data
3. **API**: Use load balancer (Nginx, HAProxy)
4. **Storage**: Move images to CDN (S3, Cloudinary)
5. **Monitoring**: Add APM tools (New Relic, DataDog)

### Code Optimization
- Add database indexes
- Implement pagination for large datasets
- Cache admin stats
- Compress responses (gzip)
- Optimize MongoDB queries

### Example Scale-Up Architecture
```
Frontend (Static CDN)
    ↓
Load Balancer (Nginx)
    ↓
Multiple API Servers
    ↓
Redis Cache
    ↓
MongoDB Cluster
    ↓
S3/CDN (Images)
```

---

## Troubleshooting Production

### MongoDB Connection Issues
```bash
# Check connection string format
# mongodb+srv://user:pass@cluster.mongodb.net/dbname

# Test connection
node -e "require('mongoose').connect(process.env.MONGODB_URI)"
```

### CORS Errors
- Verify CORS_ORIGIN matches frontend domain exactly
- Check headers in browser DevTools

### High Memory Usage
- Check for memory leaks
- Restart application
- Monitor with PM2

### Slow Queries
- Add database indexes
- Optimize queries in routes
- Use MongoDB query profiler

---

## Rollback Procedure

1. Identify bad deployment
2. Revert to previous version
3. Test in staging
4. Redeploy

Example:
```bash
git revert <commit-hash>
git push
# Redeploy
```

---

## Version Management

Keep track of API versions:
- Current: 1.0.0
- Document breaking changes
- Support old versions if needed

---

## Support & Maintenance

- Monitor error logs daily
- Apply security patches promptly
- Keep dependencies updated
- Regular database maintenance
- Performance optimization reviews
