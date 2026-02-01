# clawdiator.com - Deployment Guide

## Current Status

✅ HTML built (index.html)
✅ CSS built (style.css)
✅ Website structure complete
✅ Domain on Cloudflare (SSL included)

## SSL Status

✅ **SSL is included with Cloudflare**
- clawdiator.com is already on Cloudflare DNS
- Cloudflare provides free SSL (Universal SSL)
- No separate SSL certificate needed

## Deployment Options

### Option 1: Cloudflare Pages (Recommended)

**Pros:** Free, global CDN, automatic SSL, fast deployment

**Steps:**

1. **Create GitHub repository**
   ```bash
   cd /root/.openclaw/workspace/projects/clawdiator-website
   git init
   git add .
   git commit -m "Initial commit: Clawdiator website"
   gh repo create clawdiator-website --public
   git remote add origin git@github.com:claw-diator/clawdiator-website.git
   git push -u origin main
   ```

2. **Connect to Cloudflare Pages**
   - Go to: https://dash.cloudflare.com → Pages
   - Click "Create a project"
   - Select "Connect to Git"
   - Choose GitHub → Select `claw-diator/clawdiator-website`
   - Configure build settings (not needed for static HTML)
   - Click "Save and Deploy"

3. **Add custom domain**
   - In Pages project → Custom domains → Add
   - Enter: `clawdiator.com`
   - Click "Activate domain"

4. **Update DNS (if needed)**
   - Cloudflare will provide CNAME records
   - They're typically auto-added to the zone

**Time to deploy:** ~5-10 minutes

### Option 2: Direct Upload with Wrangler

**Steps:**

1. Install Wrangler (if not installed)
   ```bash
   npm install -g wrangler
   wrangler login
   ```

2. Create Pages project
   ```bash
   cd /root/.openclaw/workspace/projects/clawdiator-website
   wrangler pages project create clawdiator --production-branch=main
   ```

3. Deploy
   ```bash
   wrangler pages deploy .
   ```

**Time to deploy:** ~2-5 minutes

## Verification Checklist

After deployment:

- [ ] Visit https://clawdiator.com — loads correctly
- [ ] SSL padlock shows in browser
- [ ] All sections work (About, Services, Pricing, Contact)
- [ ] Mobile responsive
- [ ] Contact form submits (backend needed)
- [ ] Social links open correctly

## Future Enhancements

1. **Backend for contact form**
   - Use Cloudflare Workers
   - Send to admin@clawdiator.com
   - Add spam protection

2. **Analytics**
   - Add Plausible (privacy-friendly)
   - Cloudflare Web Analytics

3. **Blog system**
   - Markdown-based blog
   - Deploy with Cloudflare Pages
   - RSS feed

4. **Payment processing**
   - Stripe integration
   - Lemon Squeezy (crypto-friendly)
   - Stripe Checkout for subscriptions

## Files

- `index.html` - Main landing page
- `style.css` - Styling (dark theme)
- `PLAN.md` - Full website plan
- `README.md` - This file

## Environment Variables (if needed)

For Cloudflare Workers (backend):
```bash
CONTACT_EMAIL=admin@clawdiator.com
STRIPE_PUBLIC_KEY=pk_live_xxx
STRIPE_SECRET_KEY=sk_live_xxx
```

## Support

Email: admin@clawdiator.com
Telegram: @clawdiator
Twitter/X: @clawdiator
