# AM Pro Chart Analyser - Permanent Deploy Guide मराठीत

हे ॲप कायमस्वरूपी चालू ठेवण्यासाठी Vercel + Neon PostgreSQL वापरा.

## 1) GitHub वर Repository बनवा
1. GitHub dashboard वर हिरवे `Create repository` बटण दाबा.
2. Repository name टाका: `am-pro-chart-analyser`
3. `Public` निवडा.
4. `Add README` बंद ठेवा.
5. `Create repository` दाबा.

## 2) कोड GitHub मध्ये अपलोड करा
GitHub repository उघडल्यानंतर:
1. `uploading an existing file` किंवा `Add file > Upload files` दाबा.
2. या प्रोजेक्टचे सर्व files/folders upload करा.
3. `Commit changes` दाबा.

जर mobile वर अवघड वाटत असेल तर पहिल्या deploy साठी laptop/PC वापरणे सोपे आहे.

## 3) Neon वर Database तयार करा
1. https://neon.tech उघडा.
2. GitHub ने login करा.
3. New Project तयार करा.
4. Connection string / DATABASE_URL copy करा.

## 4) Vercel वर App Deploy करा
1. https://vercel.com उघडा.
2. GitHub ने login करा.
3. `Add New > Project` दाबा.
4. `am-pro-chart-analyser` repository import करा.
5. Environment Variables मध्ये add करा:
   - Key: `DATABASE_URL`
   - Value: Neon database connection string
6. `Deploy` दाबा.

## 5) Permanent Link
Deploy झाल्यावर Vercel तुम्हाला अशी permanent link देईल:
`https://am-pro-chart-analyser.vercel.app`

ही link sandbox preview सारखी गायब होणार नाही. तुमच्या Vercel account मध्ये project राहील तोपर्यंत link चालू राहील.

## Important
Trading signals educational/simulation purpose साठी आहेत. Real trading मध्ये risk असतो; stop loss वापरा.
