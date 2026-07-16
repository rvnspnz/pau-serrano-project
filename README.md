# Nursing Informatics Research Website

A complete, professional frontend-only website for academic nursing informatics research projects. This website includes all required sections for a comprehensive nursing informatics study with no backend dependencies.

## 📋 Features

✅ **Fully Frontend-Based** - No backend server required  
✅ **Responsive Design** - Works perfectly on desktop, tablet, and mobile  
✅ **Professional Styling** - Academic theme with modern UI  
✅ **Interactive Charts** - Data visualization with Chart.js  
✅ **Complete Navigation** - Easy access to all sections  
✅ **SEO Optimized** - Proper HTML structure and metadata  
✅ **Fast Loading** - Lightweight and efficient  
✅ **Easy to Deploy** - Free hosting on GitHub Pages, Netlify, or Vercel  

## 📁 Project Structure

```
nursing-informatics-site/
├── index.html           # Home page with project overview
├── profile.html         # Student profile and academic information
├── topic.html           # Topic overview and details
├── case-studies.html    # Local and international case studies
├── literature.html      # Literature and studies review
├── survey.html          # Survey questionnaire (embeds Google Forms)
├── analysis.html        # Data analysis with charts and statistics
├── references.html      # Complete reference list (APA 7th Edition)
├── styles.css           # Professional styling
├── script.js            # Interactive functionality
└── README.md            # This file
```

## 🚀 Getting Started

### Option 1: Local Development

1. Download or clone the project files to your computer
2. Open `index.html` in your web browser
3. That's it! The website works locally without any installation

### Option 2: Deploy Online

#### GitHub Pages (Free)
1. Create a GitHub repository
2. Upload all files to the repository
3. Go to Settings → Pages → Select main branch
4. Your site will be live at `https://yourusername.github.io/repository-name`

#### Netlify (Free)
1. Visit [netlify.com](https://netlify.com)
2. Drag and drop the project folder to deploy
3. Your site will be live with automatic SSL certificate

#### Vercel (Free)
1. Visit [vercel.com](https://vercel.com)
2. Import your GitHub repository or drag and drop files
3. Your site will be deployed instantly

## ✏️ Customization Guide

### 1. Update Student Information (profile.html)
Replace the placeholder text with your actual information:
- Student name
- Student ID
- Email address
- Program and course details
- Instructor information
- Academic year and semester

### 2. Add Your Topic Content (topic.html)
Update the following sections:
- Replace `[Your Selected Nursing Informatics Topic]` with your topic title
- Write your definition, importance, applications, trends, challenges, and future outlook
- Use the provided subsections as a guide

### 3. Fill in Case Studies (case-studies.html)
Add 2-4 case studies:
- Modify institution names and locations
- Write background information
- Describe implementation strategies
- Document results and outcomes
- Share lessons learned

### 4. Add Literature & Studies (literature.html)
Include your research:
- Add 3 foreign literature sources
- Add 2 local literature sources
- Add 3 foreign studies
- Add 2 local studies
- Write synthesis of common themes and gaps

### 5. Embed Google Forms Survey (survey.html)
1. Create a Google Form: [forms.google.com](https://forms.google.com)
2. Design your survey questions
3. Copy the share link
4. In `survey.html`, find this line:
   ```html
   <iframe src="https://forms.gle/YOUR_FORM_ID_HERE" title="Survey Questionnaire"></iframe>
   ```
5. Replace `YOUR_FORM_ID_HERE` with your form ID

### 6. Update Data Analysis (analysis.html)
- Modify the sample data with your actual survey results
- The charts will automatically update with new numbers
- Update frequency and percentage tables
- Revise statistical analysis and findings

### 7. Add References (references.html)
- Replace sample references with your actual sources
- Follow APA 7th Edition format
- Use citation managers (Zotero, Mendeley) to generate citations
- Maintain alphabetical order

### 8. Customize Colors (styles.css)
To change the color scheme, update the CSS variables at the top of `styles.css`:
```css
:root {
    --primary-color: #1e3a5f;      /* Dark blue */
    --secondary-color: #2563eb;    /* Bright blue */
    --accent-color: #dc2626;       /* Red */
    /* ... other colors ... */
}
```

## 🎨 Color Scheme

- **Primary Color**: #1e3a5f (Professional Navy Blue)
- **Secondary Color**: #2563eb (Bright Blue)
- **Accent Color**: #dc2626 (Red for highlights)
- **Light Background**: #f8fafc (Soft Gray)
- **Text Dark**: #1f2937 (Dark Gray)
- **Text Light**: #6b7280 (Medium Gray)

## 📊 Data Analysis Features

The data analysis page includes:
- Interactive charts using Chart.js
- Demographic distribution graphs
- Frequency and percentage tables
- Statistical analysis
- Mean scores and standard deviations
- Sample respondent data

To customize with your data:
1. Edit the numbers in the HTML tables
2. Modify Chart.js dataset values in the `<script>` section
3. Update statistical summaries

## 📱 Responsive Design

The website automatically adjusts to:
- Desktop computers (1200px+)
- Tablets (768px - 1199px)
- Mobile phones (< 768px)
- All screen orientations

Mobile-specific features:
- Collapsible hamburger menu
- Touch-friendly buttons
- Optimized table display
- Responsive font sizes

## 🔗 Navigation

All pages are interconnected through the main navigation menu:
- Home - Project overview and objectives
- Student Profile - Personal and academic information
- Topic Overview - Topic definition, importance, applications, trends
- Case Studies - Local and international examples
- Literature Review - Research synthesis
- Survey - Google Forms integration
- Data Analysis - Survey results and statistics
- References - Complete source list

## 🛠️ Browser Compatibility

Works on all modern browsers:
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📝 Content Guidelines

### Best Practices
1. **Keep it professional** - Use academic language and formal tone
2. **Be comprehensive** - Provide sufficient detail in each section
3. **Use APA citations** - Reference all sources properly
4. **Organize logically** - Follow the structure provided
5. **Proofread carefully** - Check for grammar and spelling errors
6. **Update regularly** - Keep content current throughout the semester

### Writing Tips
- Use clear, concise language
- Include headings and subheadings for readability
- Use bullet points for lists
- Provide specific examples
- Cite sources appropriately
- Maintain consistent formatting

## 📈 Data Visualization

### Charts Available
- Bar charts (case study data, demographics)
- Doughnut charts (gender distribution)
- Pie charts (proportional data)
- Radar charts (multi-dimensional comparison)

### Using Chart.js
All charts use the Chart.js library. To modify:
1. Update the data values in the canvas elements
2. Change colors in the `backgroundColor` property
3. Modify labels to match your data
4. Adjust chart type if needed

## 🔒 Data Privacy

- No data is collected or stored on servers
- Google Forms stores survey responses securely
- All processing happens locally in the browser
- No cookies or tracking (unless using analytics)

## 📤 Deployment Checklist

Before deploying, ensure:
- [ ] All text is updated with your information
- [ ] No placeholder text remains
- [ ] All links work correctly
- [ ] Charts display properly
- [ ] Survey form is embedded
- [ ] Mobile display looks good
- [ ] All pages load without errors

## 🚀 Performance Tips

- Keep images optimized and compressed
- Use the provided CSS instead of adding new styles
- Avoid heavy JavaScript plugins
- Test on multiple browsers before deployment
- Use Chrome DevTools to check performance

## ❓ Troubleshooting

### Charts Not Showing
- Ensure Chart.js CDN link is present in analysis.html
- Check browser console for JavaScript errors
- Verify data values are numbers (not strings)

### Survey Form Not Displaying
- Verify Google Forms link is correct
- Ensure iframe src has complete URL
- Check if Google Forms sharing is set to public/anyone can view

### Styling Issues
- Clear browser cache (Ctrl+Shift+Delete)
- Try different browser
- Check for CSS conflicting styles
- Verify all CSS file paths are correct

### Mobile Not Responsive
- Check viewport meta tag in HTML head
- Verify media queries in CSS
- Test with browser developer tools (F12)
- Clear browser cache

## 📞 Support & Resources

### Useful Links
- [APA Citation Guide](https://apastyle.apa.org/)
- [Chart.js Documentation](https://www.chartjs.org/)
- [Google Forms Help](https://support.google.com/forms/)
- [MDN Web Docs](https://developer.mozilla.org/)
- [W3Schools HTML/CSS](https://www.w3schools.com/)

### Citation Tools
- [Zotero](https://www.zotero.org/)
- [Mendeley](https://www.mendeley.com/)
- [EasyBib](https://www.easybib.com/)
- [Google Scholar](https://scholar.google.com/)

## 📄 License

This template is provided for academic use. Feel free to customize and deploy for your nursing informatics research project.

---

## Quick Start Checklist

1. ✅ Download all files
2. ✅ Open index.html in browser to test
3. ✅ Update profile.html with your information
4. ✅ Add your topic content to topic.html
5. ✅ Fill in case studies in case-studies.html
6. ✅ Add literature to literature.html
7. ✅ Create Google Form and embed in survey.html
8. ✅ Update data in analysis.html
9. ✅ Add references in references.html
10. ✅ Test all pages and links
11. ✅ Deploy to GitHub Pages, Netlify, or Vercel
12. ✅ Submit the website URL with your project

---

**Created**: July 2026  
**Version**: 1.0  
**Status**: Production Ready

**Enjoy building your Nursing Informatics research website!** 🏥📚
