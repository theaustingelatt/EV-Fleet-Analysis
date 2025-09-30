# EV Fleet Analysis - Queensland Luxury Rental Market

A comprehensive data-driven TOWS analysis evaluating the strategic transition of a Queensland luxury car hire business from traditional petrol vehicles to electric and hybrid fleet operations.

## 📊 Project Overview

This project analyzes the viability and strategic implications of expanding green vehicle offerings in Queensland's luxury tourism market. Using structured and semi-structured data analysis, it provides actionable recommendations for fleet expansion, market positioning, and risk mitigation.

**Key Analysis Areas:**
- Customer demand and market acceptance in the luxury segment
- Operational implications including charging infrastructure
- Financial impact on business profitability
- Vehicle brand evaluation and portfolio optimization

## 🎯 Business Context

A Queensland-based luxury car hire company serving tourists along the Queensland coast is considering a strategic pivot toward electric and hybrid vehicles to capture the emerging green tourism market. This analysis evaluates opportunities, threats, strengths, and weaknesses to guide executive decision-making.

## 🔍 Analysis Components

### Strengths Analysis
- **Green Vehicle Performance**: Analysis of current EV/hybrid fleet performance metrics (pricing, utilization, customer satisfaction)
- **Market Position**: 41% green vehicle fleet with proven premium pricing power (24-82% above petrol rates)

### Weaknesses Analysis
- **Brand Dependency**: 100% Tesla reliance in EV segment creating operational risk
- **Portfolio Gaps**: Critical inadequacy in hybrid SUV offerings (only 2 vehicles)

### Opportunities Analysis
- **Infrastructure Expansion**: Queensland Electric Super Highway rollout analysis
- **Market Gaps**: Identification of 8 high-potential expansion locations
- **Luxury EV Segment**: Untapped ultra-luxury market with only 15% penetration

### Threats Analysis
- **Brand Reputation Risk**: Tesla brand volatility impact on customer perception
- **Range Anxiety**: Consumer concerns driving preference shift toward hybrids
- **Market Trends**: Guardian news data revealing declining EV demand vs hybrid growth

## 📁 Project Structure

```
EV-Fleet-Analysis/
├── n12107841-AustinGelatt.ipynb    # Main analysis notebook
├── README.md                         # Project documentation
├── .gitignore                       # Git ignore rules
├── requirements.txt                 # Python dependencies
└── data/                            # Data files (not included in repo)
    ├── UA2-Current_vehicles.csv     # Internal fleet data
    ├── csl_ev.csv                   # QLD charging station data
    ├── ev_articles.json             # Guardian API - EV market data
    └── import_tariff.json           # Guardian API - Import/tariff data
```

## 🛠️ Technical Stack

- **Python 3.x** - Core analysis language
- **Pandas & NumPy** - Data manipulation and analysis
- **Plotly Express** - Interactive visualizations
- **BeautifulSoup4** - Web scraping Queensland government sites
- **Requests** - API integration (Guardian OpenPlatform)
- **Jupyter Notebook** - Interactive analysis environment

## 📈 Key Findings

### Strategic Recommendations

**1. Phased Expansion Strategy**
- Deploy 45-60 premium EVs across Cairns, Springfield, and Gatton
- Target $235/day average rate with 80% utilization
- Establish first-mover advantage in Electric Super Highway locations

**2. Brand Diversification Initiative**
- Reduce Tesla dependency from 100% to 60% within 18 months
- Introduce BYD, Mercedes, BMW targeting $350-400/day rates
- Establish multi-supplier maintenance agreements

**3. Hybrid Portfolio Development**
- Expand hybrid SUV fleet from 2 to 15-20 vehicles
- Target ultra-luxury segment ($400-500/day rates)
- Market positioning: "Luxury without range anxiety"

## 📊 Data Sources

1. **Internal Fleet Data** - Current vehicle performance metrics (adapted from Cornell Car Rental Dataset)
2. **Guardian OpenPlatform API** - Australian EV market trends and sentiment analysis
3. **Queensland Government** - Electric Super Highway rollout plans and charging infrastructure data
4. **QLD Open Data** - EV charging station locations

## 🚀 Usage

### Prerequisites
```bash
pip install -r requirements.txt
```

### Running the Analysis
1. Ensure data files are placed in the `data/` directory
2. Add Guardian API key to `private/guardian_key.txt`
3. Open the Jupyter notebook:
   ```bash
   jupyter notebook n12107841-AustinGelatt.ipynb
   ```
4. Run all cells to reproduce the analysis

## 💡 Skills Demonstrated

- **Data Analysis**: Complex multi-source data integration and statistical analysis
- **Business Intelligence**: TOWS framework application for strategic planning
- **Data Visualization**: Interactive dashboards using Plotly for stakeholder communication
- **API Integration**: RESTful API consumption and data extraction (Guardian OpenPlatform)
- **Web Scraping**: BeautifulSoup for government data extraction
- **Python Programming**: Pandas, NumPy, data cleaning and transformation
- **Jupyter Notebooks**: Professional documentation and reproducible analysis
- **Critical Thinking**: Ethical consideration of equity, workforce transition, and cultural impacts

## 📝 Methodology

The analysis follows a structured TOWS framework:
1. **Data Collection**: Gathering structured (CSV) and semi-structured (JSON/HTML) data
2. **Data Cleaning**: Standardizing vehicle data, normalizing city names, type conversions
3. **Exploratory Analysis**: Performance metrics, fleet composition, market trends
4. **External Analysis**: Infrastructure mapping, news sentiment analysis
5. **TOWS Matrix**: SO/WO/ST/WT strategic quadrant development
6. **Recommendations**: Actionable plans with ethical considerations

## ⚖️ Ethical Considerations

- **Equity of Access**: Addressing socio-economic barriers to sustainable transport
- **Workforce Transition**: Supporting staff retraining and job security
- **Cultural Sensitivity**: Incorporating Indigenous perspectives on sustainability

## 🎓 Academic Context

This analysis was completed as part of IAB303 - Data Analytics coursework at Queensland University of Technology (QUT), demonstrating practical application of business analytics techniques to real-world strategic decision-making.

## 📧 Contact

**Austin Gelatt**
Student ID: n12107841

---

*Note: This project uses anonymized/adapted data for educational purposes. Data files are not included in the repository to respect privacy and licensing.*
