classDiagram
    %% 用户管理模块
    class User {
        -userId: String
        -username: String
        -email: String
        -password: String
        -profile: UserProfile
        -preferences: UserPreferences
        +register(): boolean
        +login(): boolean
        +updateProfile(): void
        +getHealthGoals(): HealthGoal
    }
    
    class UserProfile {
        -profileId: String
        -height: double
        -weight: double
        -age: int
        -gender: String
        -activityLevel: String
        -healthGoals: List~HealthGoal~
        +calculateBMI(): double
        +updateHealthGoals(): void
        +getDailyCalorieTarget(): int
    }
    
    class UserPreferences {
        -preferenceId: String
        -dietaryRestrictions: List~String~
        -cuisinePreferences: List~String~
        -notificationSettings: NotificationSettings
        +updatePreferences(): void
        +getRestrictions(): List~String~
    }
    
    %% 食物识别模块
    class FoodRecognitionService {
        -recognitionStrategies: Map~String, RecognitionStrategy~
        -currentStrategy: RecognitionStrategy
        +recognizeFood(ImageData): RecognitionResult
        +switchStrategy(String): void
        +validateImage(ImageData): boolean
    }
    
    class RecognitionStrategy {
        <<interface>>
        +analyze(ImageData): RecognitionResult
        +getConfidence(): double
    }
    
    class AIRecognitionStrategy {
        -modelPath: String
        -confidenceThreshold: double
        +analyze(ImageData): RecognitionResult
        +loadModel(): void
        +preprocessImage(ImageData): ProcessedImage
    }
    
    class ManualInputStrategy {
        -foodDatabase: FoodDatabase
        +analyze(ImageData): RecognitionResult
        +searchFood(String): List~FoodItem~
    }
    
    class RecognitionResult {
        -resultId: String
        -foodItems: List~FoodItem~
        -confidence: double
        -processingTime: long
        -imageUrl: String
        +getMainIngredients(): List~String~
        +isConfident(): boolean
    }
    
    class FoodItem {
        -foodId: String
        -name: String
        -category: String
        -cuisine: String
        -portion: Portion
        -nutritionInfo: NutritionInfo
        +getCalories(): double
        +getProtein(): double
        +getFat(): double
        +getCarbs(): double
    }
    
    %% 营养分析模块
    class NutritionAnalyzer {
        -analysisStrategies: Map~String, AnalysisStrategy~
        +analyzeNutrition(List~FoodItem~): NutritionReport
        +calculateDailyTotals(): NutritionSummary
        +compareWithGoals(): NutritionGap
    }
    
    class AnalysisStrategy {
        <<interface>>
        +calculate(List~FoodItem~): NutritionInfo
        +validate(NutritionInfo): boolean
    }
    
    class StandardAnalysisStrategy {
        -nutritionDatabase: NutritionDatabase
        +calculate(List~FoodItem~): NutritionInfo
        +lookupNutrition(String): NutritionInfo
    }
    
    class PersonalizedAnalysisStrategy {
        -userProfile: UserProfile
        -baseStrategy: AnalysisStrategy
        +calculate(List~FoodItem~): NutritionInfo
        +adjustForPersonalFactors(): NutritionInfo
    }
    
    class NutritionInfo {
        -calories: double
        -protein: double
        -fat: double
        -carbohydrates: double
        -fiber: double
        -sugar: double
        -sodium: double
        +getTotalCalories(): double
        +getMacronutrientRatio(): Map~String, double~
        +isBalanced(): boolean
    }
    
    %% 健康推荐模块
    class HealthRecommendationEngine {
        -recommendationStrategies: List~RecommendationStrategy~
        -userProfile: UserProfile
        +generateRecommendations(): List~Recommendation~
        +getAlternativeFoods(FoodItem): List~FoodItem~
        +createMealPlan(): MealPlan
    }
    
    class RecommendationStrategy {
        <<interface>>
        +generate(UserProfile, NutritionInfo): List~Recommendation~
    }
    
    class BalancedDietStrategy {
        -nutritionGuidelines: NutritionGuidelines
        +generate(UserProfile, NutritionInfo): List~Recommendation~
        +checkNutrientBalance(): List~NutrientGap~
    }
    
    class WeightManagementStrategy {
        -targetWeight: double
        -timeframe: int
        +generate(UserProfile, NutritionInfo): List~Recommendation~
        +calculateCalorieDeficit(): int
    }
    
    class Recommendation {
        -recommendationId: String
        -type: String
        -description: String
        -priority: int
        -actionableSteps: List~String~
        +isApplicable(): boolean
        +getImpact(): String
    }
    
    %% 数据管理模块
    class DietaryRecordManager {
        -records: List~DietaryRecord~
        -storage: DataStorage
        +saveRecord(DietaryRecord): boolean
        +getHistory(DateRange): List~DietaryRecord~
        +generateTrends(): TrendAnalysis
        +exportData(): ExportData
    }
    
    class DietaryRecord {
        -recordId: String
        -userId: String
        -timestamp: DateTime
        -foodItems: List~FoodItem~
        -nutritionInfo: NutritionInfo
        -mealType: String
        +getTotalCalories(): double
        +addFoodItem(FoodItem): void
        +removeFoodItem(String): void
    }
    
    class DataVisualizationService {
        -chartGenerators: Map~String, ChartGenerator~
        +generateTrendChart(List~DietaryRecord~): Chart
        +generateNutritionPieChart(NutritionInfo): Chart
        +generateProgressChart(UserProfile): Chart
    }
    
    %% 系统管理模块
    class SystemAdministrator {
        -adminId: String
        -permissions: List~String~
        +monitorSystem(): SystemStatus
        +manageUsers(): void
        +backupData(): boolean
        +configureSystem(): void
    }
    
    class SystemMonitor {
        -metrics: List~PerformanceMetric~
        +collectMetrics(): List~PerformanceMetric~
        +checkThresholds(): List~Alert~
        +generateReport(): MonitoringReport
    }
    
    %% 关系定义
    User ||--o{ UserProfile : has
    User ||--o{ UserPreferences : has
    User ||--o{ DietaryRecord : creates
    User --> HealthRecommendationEngine : uses
    
    FoodRecognitionService ..|> RecognitionStrategy : implements
    FoodRecognitionService --> RecognitionResult : produces
    AIRecognitionStrategy --|> RecognitionStrategy : implements
    ManualInputStrategy --|> RecognitionStrategy : implements
    
    RecognitionResult ||--o{ FoodItem : contains
    FoodItem ||--|| NutritionInfo : has
    FoodItem ||--|| Portion : has
    
    NutritionAnalyzer ..|> AnalysisStrategy : implements
    StandardAnalysisStrategy --|> AnalysisStrategy : implements
    PersonalizedAnalysisStrategy --|> AnalysisStrategy : implements
    
    HealthRecommendationEngine ..|> RecommendationStrategy : implements
    BalancedDietStrategy --|> RecommendationStrategy : implements
    WeightManagementStrategy --|> RecommendationStrategy : implements
    
    DietaryRecordManager ||--o{ DietaryRecord : manages
    DietaryRecordManager --> DataVisualizationService : uses
    DietaryRecord ||--|| NutritionInfo : contains
    
    SystemAdministrator ||--|| SystemMonitor : uses
