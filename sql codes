SELECT 
    CustomerId,
    Balance,
    EstimatedSalary,
    NumOfProducts,
    IsActiveMember,
    Exited,
    CASE 
        WHEN IsActiveMember = 1 AND NumOfProducts >= 2 THEN 'Active Engaged'
        WHEN IsActiveMember = 0 AND NumOfProducts = 1 THEN 'Inactive Disengaged'
        WHEN IsActiveMember = 1 AND NumOfProducts = 1 THEN 'Active Low-Product'
        WHEN IsActiveMember = 0 AND Balance > 50000 THEN 'Inactive High-Balance (At-Risk)'
        ELSE 'Standard Customer'
    END AS Engagement_Profile
FROM project;

SELECT 
    NumOfProducts,
    COUNT(CustomerId) AS Total_Customers,
    SUM(Exited) AS Churned_Customers,
    (SUM(Exited) * 100.0 / COUNT(CustomerId)) AS Churn_Percentage
FROM project
GROUP BY NumOfProducts
ORDER BY NumOfProducts;

SELECT 
    COUNT(CustomerId) AS Total_High_Balance_Inactive,
    SUM(Exited) AS Churned_High_Balance,
    (SUM(Exited) * 100.0 / COUNT(CustomerId)) AS Risk_Percentage
FROM project
WHERE Balance > 100000 AND IsActiveMember = 0;


SELECT 
    HasCrCard,
    COUNT(CustomerId) AS Total_Customers,
    (SUM(Exited) * 100.0 / COUNT(CustomerId)) AS Churn_Percentage
FROM project
GROUP BY HasCrCard;

SELECT 
    IsActiveMember,
    NumOfProducts,
    COUNT(CustomerId) AS Customer_Count,
    (SUM(Exited) * 100.0 / COUNT(CustomerId)) AS Churn_Rate
FROM project 
GROUP BY IsActiveMember, NumOfProducts
ORDER BY IsActiveMember DESC, NumOfProducts DESC;
