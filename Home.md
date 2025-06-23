<html>
<body>
<!--StartFragment--><h1 data-start="213" data-end="292"><strong data-start="215" data-end="292">Customer Personality Analysis: Data Cleaning &amp; Preprocessing Using Python</strong></h1>
<h2 data-start="294" data-end="317"><strong data-start="297" data-end="317">Project Overview</strong></h2>
<p data-start="319" data-end="761">This project involved performing comprehensive data cleaning and preprocessing on a real-world customer dataset consisting of ~90,000 records. The dataset included customer demographic attributes (age, income, education, etc.), marketing campaign responses, and spending behavior. The objective was to clean the raw data using Python and Pandas, enabling accurate and efficient analysis for downstream business intelligence or modeling tasks.</p>
<hr data-start="763" data-end="766">
<h2 data-start="768" data-end="785"><strong data-start="771" data-end="785">Objectives</strong></h2>
<ul data-start="786" data-end="1100">
<li data-start="786" data-end="838">
<p data-start="788" data-end="838">Identify and treat missing values and duplicates</p>
</li>
<li data-start="839" data-end="886">
<p data-start="841" data-end="886">Standardize column headers and textual data</p>
</li>
<li data-start="887" data-end="943">
<p data-start="889" data-end="943">Correct data types for consistency and compatibility</p>
</li>
<li data-start="944" data-end="999">
<p data-start="946" data-end="999">Handle numerical outliers using statistical methods</p>
</li>
<li data-start="1000" data-end="1054">
<p data-start="1002" data-end="1054">Generate detailed reports summarizing data quality</p>
</li>
<li data-start="1055" data-end="1100">
<p data-start="1057" data-end="1100">Deliver a cleaned, analysis-ready dataset</p>
</li>
</ul>
<hr data-start="1102" data-end="1105">
<h2 data-start="1107" data-end="1139"><strong data-start="1110" data-end="1139">Tools &amp; Technologies Used</strong></h2>
<ul data-start="1140" data-end="1307">
<li data-start="1140" data-end="1154">
<p data-start="1142" data-end="1154"><strong data-start="1142" data-end="1154">Python 3</strong></p>
</li>
<li data-start="1155" data-end="1200">
<p data-start="1157" data-end="1200"><strong data-start="1157" data-end="1167">Pandas</strong> (data manipulation and analysis)</p>
</li>
<li data-start="1201" data-end="1250">
<p data-start="1203" data-end="1250"><strong data-start="1203" data-end="1218">ExcelWriter</strong> (multi-sheet report generation)</p>
</li>
<li data-start="1251" data-end="1307">
<p data-start="1253" data-end="1307"><strong data-start="1253" data-end="1277">Google Colab / Drive</strong> (for cloud-based development)</p>
</li>
</ul>
<hr data-start="1309" data-end="1312">
<h2 data-start="1314" data-end="1343"><strong data-start="1317" data-end="1343">Data Cleaning Workflow</strong></h2>
<h3 data-start="1345" data-end="1376">1. <strong data-start="1352" data-end="1376">Column Normalization</strong></h3>
<ul data-start="1377" data-end="1549">
<li data-start="1377" data-end="1504">
<p data-start="1379" data-end="1504">Renamed columns using lowercase and underscore format for uniformity and ease of access (e.g., <code data-start="1474" data-end="1486">CustomerID</code> → <code data-start="1489" data-end="1502">customer_id</code>).</p>
</li>
<li data-start="1505" data-end="1549">
<p data-start="1507" data-end="1549">Removed whitespace and special characters.</p>
</li>
</ul>
<h3 data-start="1551" data-end="1593">2. <strong data-start="1558" data-end="1593">Duplicate Detection and Removal</strong></h3>
<ul data-start="1594" data-end="1714">
<li data-start="1594" data-end="1654">
<p data-start="1596" data-end="1654">Identified duplicate records using <code data-start="1631" data-end="1646">.duplicated()</code> method.</p>
</li>
<li data-start="1655" data-end="1714">
<p data-start="1657" data-end="1714">Removed all duplicates to ensure one record per customer.</p>
</li>
</ul>
<h3 data-start="1716" data-end="1750">3. <strong data-start="1723" data-end="1750">Missing Value Treatment</strong></h3>
<ul data-start="1751" data-end="1923">
<li data-start="1751" data-end="1818">
<p data-start="1753" data-end="1818">Detected missing values and calculated both count and percentage.</p>
</li>
<li data-start="1819" data-end="1923">
<p data-start="1821" data-end="1923">Used <strong data-start="1826" data-end="1847">median imputation</strong> to fill missing numerical data, maintaining the original data distribution.</p>
</li>
</ul>
<h3 data-start="1925" data-end="1967">4. <strong data-start="1932" data-end="1967">Standardization of Textual Data</strong></h3>
<ul data-start="1968" data-end="2102">
<li data-start="1968" data-end="2102">
<p data-start="1970" data-end="2102">Cleaned and normalized string values (e.g., <code data-start="2014" data-end="2022">gender</code>, <code data-start="2024" data-end="2035">education</code>, <code data-start="2037" data-end="2053">marital_status</code>) by trimming spaces and converting to lowercase.</p>
</li>
</ul>
<h3 data-start="2104" data-end="2135">5. <strong data-start="2111" data-end="2135">Data Type Correction</strong></h3>
<ul data-start="2136" data-end="2306">
<li data-start="2136" data-end="2234">
<p data-start="2138" data-end="2234">Ensured that numeric fields like <code data-start="2171" data-end="2176">age</code> and <code data-start="2181" data-end="2189">income</code> had appropriate data types (<code data-start="2218" data-end="2223">int</code>, <code data-start="2225" data-end="2232">float</code>).</p>
</li>
<li data-start="2235" data-end="2306">
<p data-start="2237" data-end="2306">Verified data integrity by enforcing correct types across all fields.</p>
</li>
</ul>
<h3 data-start="2308" data-end="2350">6. <strong data-start="2315" data-end="2350">Outlier Detection and Treatment</strong></h3>
<ul data-start="2351" data-end="2536">
<li data-start="2351" data-end="2455">
<p data-start="2353" data-end="2455">Applied the <strong data-start="2365" data-end="2394">Interquartile Range (IQR)</strong> method to detect and clip outliers in all numerical columns.</p>
</li>
<li data-start="2456" data-end="2536">
<p data-start="2458" data-end="2536">Ensured that outliers did not skew the dataset or impact statistical modeling.</p>
</li>
</ul>
<h3 data-start="2538" data-end="2575">7. <strong data-start="2545" data-end="2575">Data Summary and Reporting</strong></h3>
<ul data-start="2576" data-end="2769">
<li data-start="2576" data-end="2769">
<p data-start="2578" data-end="2622">Created an automated Excel report including:</p>
<ul data-start="2625" data-end="2769">
<li data-start="2625" data-end="2658">
<p data-start="2627" data-end="2658">A sample of the cleaned dataset</p>
</li>
<li data-start="2661" data-end="2687">
<p data-start="2663" data-end="2687">A missing values summary</p>
</li>
<li data-start="2690" data-end="2739">
<p data-start="2692" data-end="2739">Descriptive statistics for all numerical fields</p>
</li>
<li data-start="2742" data-end="2769">
<p data-start="2744" data-end="2769">Outlier counts per column</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="2771" data-end="2793">8. <strong data-start="2778" data-end="2793">Data Export</strong></h3>
<ul data-start="2794" data-end="2940">
<li data-start="2794" data-end="2853">
<p data-start="2796" data-end="2853">Saved the cleaned dataset as <code data-start="2825" data-end="2852">Cleaned_Customer_Data.csv</code>.</p>
</li>
<li data-start="2854" data-end="2940">
<p data-start="2856" data-end="2940">Exported all summaries in a structured Excel file named <code data-start="2912" data-end="2939">Data_Cleaning_Report.xlsx</code>.</p>
</li>
</ul>
<hr data-start="2942" data-end="2945">
<h2 data-start="2947" data-end="2978"><strong data-start="2950" data-end="2978">Results and Deliverables</strong></h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Component | Result
-- | --
Duplicates Removed | Yes (100%)
Missing Values Handled | Yes (All numerical fields via median)
Column Consistency | Achieved
Outliers Treated | Yes (via IQR)
Cleaned Dataset | Delivered as CSV
Summary Report | Excel file with 4 sheets

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" class="icon"><path d="M12.668 10.667C12.668 9.95614 12.668 9.46258 12.6367 9.0791C12.6137 8.79732 12.5758 8.60761 12.5244 8.46387L12.4688 8.33399C12.3148 8.03193 12.0803 7.77885 11.793 7.60254L11.666 7.53125C11.508 7.45087 11.2963 7.39395 10.9209 7.36328C10.5374 7.33197 10.0439 7.33203 9.33301 7.33203H6.5C5.78896 7.33203 5.29563 7.33195 4.91211 7.36328C4.63016 7.38632 4.44065 7.42413 4.29688 7.47559L4.16699 7.53125C3.86488 7.68518 3.61186 7.9196 3.43555 8.20703L3.36524 8.33399C3.28478 8.49198 3.22795 8.70352 3.19727 9.0791C3.16595 9.46259 3.16504 9.95611 3.16504 10.667V13.5C3.16504 14.211 3.16593 14.7044 3.19727 15.0879C3.22797 15.4636 3.28473 15.675 3.36524 15.833L3.43555 15.959C3.61186 16.2466 3.86474 16.4807 4.16699 16.6348L4.29688 16.6914C4.44063 16.7428 4.63025 16.7797 4.91211 16.8027C5.29563 16.8341 5.78896 16.835 6.5 16.835H9.33301C10.0439 16.835 10.5374 16.8341 10.9209 16.8027C11.2965 16.772 11.508 16.7152 11.666 16.6348L11.793 16.5645C12.0804 16.3881 12.3148 16.1351 12.4688 15.833L12.5244 15.7031C12.5759 15.5594 12.6137 15.3698 12.6367 15.0879C12.6681 14.7044 12.668 14.211 12.668 13.5V10.667ZM13.998 12.665C14.4528 12.6634 14.8011 12.6602 15.0879 12.6367C15.4635 12.606 15.675 12.5492 15.833 12.4688L15.959 12.3975C16.2466 12.2211 16.4808 11.9682 16.6348 11.666L16.6914 11.5361C16.7428 11.3924 16.7797 11.2026 16.8027 10.9209C16.8341 10.5374 16.835 10.0439 16.835 9.33301V6.5C16.835 5.78896 16.8341 5.29563 16.8027 4.91211C16.7797 4.63025 16.7428 4.44063 16.6914 4.29688L16.6348 4.16699C16.4807 3.86474 16.2466 3.61186 15.959 3.43555L15.833 3.36524C15.675 3.28473 15.4636 3.22797 15.0879 3.19727C14.7044 3.16593 14.211 3.16504 13.5 3.16504H10.667C9.9561 3.16504 9.46259 3.16595 9.0791 3.19727C8.79739 3.22028 8.6076 3.2572 8.46387 3.30859L8.33399 3.36524C8.03176 3.51923 7.77886 3.75343 7.60254 4.04102L7.53125 4.16699C7.4508 4.32498 7.39397 4.53655 7.36328 4.91211C7.33985 5.19893 7.33562 5.54719 7.33399 6.00195H9.33301C10.022 6.00195 10.5791 6.00131 11.0293 6.03809C11.4873 6.07551 11.8937 6.15471 12.2705 6.34668L12.4883 6.46875C12.984 6.7728 13.3878 7.20854 13.6533 7.72949L13.7197 7.87207C13.8642 8.20859 13.9292 8.56974 13.9619 8.9707C13.9987 9.42092 13.998 9.97799 13.998 10.667V12.665ZM18.165 9.33301C18.165 10.022 18.1657 10.5791 18.1289 11.0293C18.0961 11.4302 18.0311 11.7914 17.8867 12.1279L17.8203 12.2705C17.5549 12.7914 17.1509 13.2272 16.6553 13.5313L16.4365 13.6533C16.0599 13.8452 15.6541 13.9245 15.1963 13.9619C14.8593 13.9895 14.4624 13.9935 13.9951 13.9951C13.9935 14.4624 13.9895 14.8593 13.9619 15.1963C13.9292 15.597 13.864 15.9576 13.7197 16.2939L13.6533 16.4365C13.3878 16.9576 12.9841 17.3941 12.4883 17.6982L12.2705 17.8203C11.8937 18.0123 11.4873 18.0915 11.0293 18.1289C10.5791 18.1657 10.022 18.165 9.33301 18.165H6.5C5.81091 18.165 5.25395 18.1657 4.80371 18.1289C4.40306 18.0962 4.04235 18.031 3.70606 17.8867L3.56348 17.8203C3.04244 17.5548 2.60585 17.151 2.30176 16.6553L2.17969 16.4365C1.98788 16.0599 1.90851 15.6541 1.87109 15.1963C1.83431 14.746 1.83496 14.1891 1.83496 13.5V10.667C1.83496 9.978 1.83432 9.42091 1.87109 8.9707C1.90851 8.5127 1.98772 8.10625 2.17969 7.72949L2.30176 7.51172C2.60586 7.0159 3.04236 6.6122 3.56348 6.34668L3.70606 6.28027C4.04237 6.136 4.40303 6.07083 4.80371 6.03809C5.14051 6.01057 5.53708 6.00551 6.00391 6.00391C6.00551 5.53708 6.01057 5.14051 6.03809 4.80371C6.0755 4.34588 6.15483 3.94012 6.34668 3.56348L6.46875 3.34473C6.77282 2.84912 7.20856 2.44514 7.72949 2.17969L7.87207 2.11328C8.20855 1.96886 8.56979 1.90385 8.9707 1.87109C9.42091 1.83432 9.978 1.83496 10.667 1.83496H13.5C14.1891 1.83496 14.746 1.83431 15.1963 1.87109C15.6541 1.90851 16.0599 1.98788 16.4365 2.17969L16.6553 2.30176C17.151 2.60585 17.5548 3.04244 17.8203 3.56348L17.8867 3.70606C18.031 4.04235 18.0962 4.40306 18.1289 4.80371C18.1657 5.25395 18.165 5.81091 18.165 6.5V9.33301Z"></path></svg></button></span></div></div></div></div>
<hr data-start="3286" data-end="3289">
<h2 data-start="3291" data-end="3311"><strong data-start="3294" data-end="3311">Key Takeaways</strong></h2>
<ul data-start="3313" data-end="3732">
<li data-start="3313" data-end="3385">
<p data-start="3315" data-end="3385">Gained practical experience in real-world data cleaning using Pandas</p>
</li>
<li data-start="3386" data-end="3469">
<p data-start="3388" data-end="3469">Built confidence in handling missing data, duplicates, and data type mismatches</p>
</li>
<li data-start="3470" data-end="3547">
<p data-start="3472" data-end="3547">Learned to create automated reporting pipelines for data quality auditing</p>
</li>
<li data-start="3548" data-end="3619">
<p data-start="3550" data-end="3619">Improved understanding of outlier detection techniques (IQR method)</p>
</li>
<li data-start="3620" data-end="3732">
<p data-start="3622" data-end="3732">Reinforced knowledge of data preprocessing, a critical step in any data analysis or machine learning project</p>
</li>
</ul>
<hr data-start="3734" data-end="3737">
<h2 data-start="3739" data-end="3756"><strong data-start="3742" data-end="3756">Conclusion</strong></h2>
<p data-start="3758" data-end="4090">The project delivered a fully cleaned and standardized dataset ready for use in customer segmentation, behavioral modeling, and marketing analytics. By applying industry-standard preprocessing techniques, the data was transformed into a reliable and structured format, enabling accurate and insightful analysis in subsequent stages.</p>
<p data-start="4092" data-end="4361">This work demonstrates a strong understanding of data cleaning principles and proficiency in using Python for scalable data preprocessing. It also highlights the ability to prepare raw datasets independently — a critical skill for any data analyst or data science role.</p>
<!--EndFragment-->
</body>
</html>