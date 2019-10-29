![](https://www.assembla.com//spaces/MDSS/documents/b42X-irrar5iOgacwqjQYw/download/b42X-irrar5iOgacwqjQYw)![](https://www.assembla.com//spaces/MDSS/documents/b_IuB8rrar5j_dacwqjQYw/download/b_IuB8rrar5j_dacwqjQYw)

In order to help us learn how this system works better, lets follow it through with an example use case:

### ![](https://www.assembla.com//spaces/MDSS/documents/cz1do8p14r5jT8acwqjQXA/download/cz1do8p14r5jT8acwqjQXA)

## Query Construction

A [QueryBuilder](/wiki/show/MDSS/QueryBuilder) query can be constructed (and then executed) by invoking the construct() method. This action is broken down into three main steps:

### 1\. Initial Construct

This phase is dominated by the powerful [ValueQueryParser](/wiki/show/MDSS/ValueQueryParser), provided by Runway SDK, which reads the XML configuration file sent from the client to populate an initial [ValueQuery](/wiki/show/MDSS/ValueQuery). Here is the XML sent from the client for our example use case:

<pre><span style="color:#666600"><?</span><span style="color:#000000">xml version</span><span style="color:#666600">=</span><span style="color:#008800">"1.0"</span> <span style="color:#000000">encoding</span><span style="color:#666600">=</span><span style="color:#008800">"UTF-8"</span><span style="color:#666600">?></span> <span style="color:#000000"></span> <span style="color:#000088"><query></span> <span style="color:#000000"></span> <span style="color:#000088"><entities></span> <span style="color:#000000"></span> <span style="color:#000088"><entity></span> <span style="color:#000000"></span> <span style="color:#000088"><type></span><span style="color:#000000">dss.vector.solutions.irs.InsecticideBrand</span><span style="color:#000088"></type></span> <span style="color:#000000"></span> <span style="color:#000088"><alias></span><span style="color:#000000">dss.vector.solutions.irs.InsecticideBrand</span><span style="color:#000088"></alias></span> <span style="color:#000000"></span> <span style="color:#000088"><criteria</span> <span style="color:#000000"></span> <span style="color:#000088">/></span> <span style="color:#000000"></span> <span style="color:#000088"></entity></span> <span style="color:#000000"></span> <span style="color:#000088"><entity></span> <span style="color:#000000"></span> <span style="color:#000088"><type></span><span style="color:#000000">dss.vector.solutions.irs.AbstractSpray</span><span style="color:#000088"></type></span> <span style="color:#000000"></span> <span style="color:#000088"><alias></span><span style="color:#000000">dss.vector.solutions.irs.AbstractSpray</span><span style="color:#000088"></alias></span> <span style="color:#000000"></span> <span style="color:#000088"><criteria</span> <span style="color:#000000"></span> <span style="color:#000088">/></span> <span style="color:#000000"></span> <span style="color:#000088"></entity></span> <span style="color:#000000"></span> <span style="color:#000088"></entities></span> <span style="color:#000000"></span> <span style="color:#000088"><select></span> <span style="color:#000000"></span> <span style="color:#000088"><selectable></span> <span style="color:#000000"></span> <span style="color:#000088"><sqlcharacter></span> <span style="color:#000000"></span> <span style="color:#000088"><name></span><span style="color:#000000">sprayteam_defaultLocale</span><span style="color:#000088"></name></span> <span style="color:#000000"></span> <span style="color:#000088"><userAlias></span><span style="color:#000000">sprayteam_defaultLocale</span><span style="color:#000088"></userAlias></span> <span style="color:#000000"></span> <span style="color:#000088"><userDisplayLabel></span><span style="color:#000000">Spray team</span><span style="color:#000088"></userDisplayLabel></span> <span style="color:#000000"></span> <span style="color:#000088"><isaggregate></span><span style="color:#000000">false</span><span style="color:#000088"></isaggregate></span> <span style="color:#000000"></span> <span style="color:#000088"></sqlcharacter></span> <span style="color:#000000"></span> <span style="color:#000088"></selectable></span> <span style="color:#000000"></span> <span style="color:#000088"><selectable></span> <span style="color:#000000"></span> <span style="color:#000088"><sqlcharacter></span> <span style="color:#000000"></span> <span style="color:#000088"><name></span><span style="color:#000000">activeIngredient_displayLabel</span><span style="color:#000088"></name></span> <span style="color:#000000"></span> <span style="color:#000088"><userAlias></span><span style="color:#000000">activeIngredient_spray</span><span style="color:#000088"></userAlias></span> <span style="color:#000000"></span> <span style="color:#000088"><userDisplayLabel></span><span style="color:#000000">Active ingredient</span><span style="color:#000088"></userDisplayLabel></span> <span style="color:#000000"></span> <span style="color:#000088"><isaggregate></span><span style="color:#000000">false</span><span style="color:#000088"></isaggregate></span> <span style="color:#000000"></span> <span style="color:#000088"></sqlcharacter></span> <span style="color:#000000"></span> <span style="color:#000088"></selectable></span> <span style="color:#000000"></span> <span style="color:#000088"><selectable></span> <span style="color:#000000"></span> <span style="color:#000088"><sqlcharacter></span> <span style="color:#000000"></span> <span style="color:#000088"><name></span><span style="color:#000000">DATEGROUP_EPIWEEK</span><span style="color:#000088"></name></span> <span style="color:#000000"></span> <span style="color:#000088"><userAlias></span><span style="color:#000000">dategroup_epiweek</span><span style="color:#000088"></userAlias></span> <span style="color:#000000"></span> <span style="color:#000088"><userDisplayLabel></span><span style="color:#000000">Epi week</span><span style="color:#000088"></userDisplayLabel></span> <span style="color:#000000"></span> <span style="color:#000088"><isaggregate></span><span style="color:#000000">false</span><span style="color:#000088"></isaggregate></span> <span style="color:#000000"></span> <span style="color:#000088"></sqlcharacter></span> <span style="color:#000000"></span> <span style="color:#000088"></selectable></span> <span style="color:#000000"></span> <span style="color:#000088"></select></span> <span style="color:#000000"></span> <span style="color:#000088"><groupby</span> <span style="color:#000000"></span> <span style="color:#000088">/></span> <span style="color:#000000"></span> <span style="color:#000088"><having</span> <span style="color:#000000"></span> <span style="color:#000088">/></span> <span style="color:#000000"></span> <span style="color:#000088"><orderby</span> <span style="color:#000000"></span> <span style="color:#000088">/></span> <span style="color:#000000"></span> <span style="color:#000088"></query></span></pre>

Aggregation Level

The [ValueQuery](/wiki/show/MDSS/ValueQuery) WHERE criteria pertaining to _aggregation_level_ is set from the incoming XML via the _<criteria>_ tag. The IRS codebase contains a class called _[CriteriaInterceptor](/wiki/show/MDSS/CriteriaInterceptor)_ which is used to detect the current aggregation level, and the IRSQB hasLevel1 will read it from the [CriteriaInterceptor](/wiki/show/MDSS/CriteriaInterceptor). These aggregation levels refer to whether or not the end query includes data from this level. If the user does not specify any levels, then all levels are included.

### 2\. Construct

This is where the real magic happens and it all centers around the _requiredAliases_ IRS variable. _requiredAliases_ maintains a current list of all the columns to be included in the final query, and the columns are grouped depending on which view they are associated with. In our current example, this is what the _requiredAliases_ variable gets set to:

<pre><span style="color:#666666">{</span> <span style="color:#555555">   </span><span style="color:#555555">resourceTargetView=</span><span style="color:#555555">   </span><span style="color:#666666">[  </span>
<span style="color:#555555">   </span><span style="color:#666666">]</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">sprayView=</span><span style="color:#555555">   </span><span style="color:#666666">[</span> <span style="color:#555555">   </span><span style="color:#555555">   </span><span style="color:#555555">id</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">   </span><span style="color:#555555">sprayteam_defaultLocale</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">   </span><span style="color:#555555">dategroup_epiweek</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">   </span><span style="color:#555555">brand</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">   </span><span style="color:#555555">spray_date</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">   </span><span style="color:#555555">disease</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">   </span><span style="color:#555555">activeIngredient_spray</span> <span style="color:#555555">   </span><span style="color:#666666">]</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">plannedTeamRollup=</span><span style="color:#555555">   </span><span style="color:#666666">[  </span>
<span style="color:#555555">   </span><span style="color:#666666">]</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">insecticideView=</span><span style="color:#555555">   </span><span style="color:#666666">[  </span>
<span style="color:#555555">   </span><span style="color:#666666">]</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">plannedOperator=</span><span style="color:#555555">   </span><span style="color:#666666">[  </span>
<span style="color:#555555">   </span><span style="color:#666666">]</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">plannedArea=</span><span style="color:#555555">   </span><span style="color:#666666">[  </span>
<span style="color:#555555">   </span><span style="color:#666666">]</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">plannedTeamResults=</span><span style="color:#555555">   </span><span style="color:#666666">[  </span>
<span style="color:#555555">   </span><span style="color:#666666">]</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">spraySummaryView=</span><span style="color:#555555">   </span><span style="color:#666666">[  </span>
<span style="color:#555555">   </span><span style="color:#666666">]</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">geoTargetView=</span><span style="color:#555555">   </span><span style="color:#666666">[  </span>
<span style="color:#555555">   </span><span style="color:#666666">]</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">dateGroups=</span><span style="color:#555555">   </span><span style="color:#666666">[</span> <span style="color:#555555">   </span><span style="color:#555555">   </span><span style="color:#555555">dategroup_epiweek</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">   </span><span style="color:#555555">spray_date</span> <span style="color:#555555">   </span><span style="color:#666666">]</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">dateExtrapolationView=</span><span style="color:#555555">   </span><span style="color:#666666">[  </span>
<span style="color:#555555">   </span><span style="color:#666666">]</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">plannedTeam=</span><span style="color:#555555">   </span><span style="color:#666666">[  </span>
<span style="color:#555555">   </span><span style="color:#666666">]</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">allActuals=</span><span style="color:#555555">   </span><span style="color:#666666">[</span> <span style="color:#555555">   </span><span style="color:#555555">   </span><span style="color:#555555">id</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">   </span><span style="color:#555555">sprayteam_defaultLocale</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">   </span><span style="color:#555555">dategroup_epiweek</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">   </span><span style="color:#555555">brand</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">   </span><span style="color:#555555">spray_date</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">   </span><span style="color:#555555">disease</span><span style="color:#666666">,</span> <span style="color:#555555">   </span><span style="color:#555555">   </span><span style="color:#555555">activeIngredient_spray</span> <span style="color:#555555">   </span><span style="color:#666666">]</span> <span style="color:#666666">}</span></pre>

This is the JSON representation of the in memory java [HashMap](/wiki/show/MDSS/HashMap) that this variable gets set to. Each one of these arrays in the hash map is the representation of a View that will get generated and used to build our final _SELECT_ statement.

About allActuals

<div>In the system the recording phase (as opposed to planning) is often referred to actuals, so the The [AllActuals](/wiki/show/MDSS/AllActuals) View is calculated from the aggregates of spray data from levels 1, 2 and 3\. When the user selects, for example, epi_week, the system builds a column (_spray_date_) in the [AllActuals](/wiki/show/MDSS/AllActuals) view which is the aggregated _spray_date_ from all levels. This means, that in the final resultant _SELECT_ statement, the _spray_date_ is selected from the [AllActuals](/wiki/show/MDSS/AllActuals) view which includes the _spray_date_ from all spray levels. This [AllActuals](/wiki/show/MDSS/AllActuals) table contains both spray activity (number of houses sprayed, spray cans used, etc.) and spray targets (targets set on the spray date).</div>

[ResourceTargetView](/wiki/show/MDSS/ResourceTargetView)

<div>This view aggregates the resource_target table, converting the targets for each epi week into a view with the relevant data. The resource_target table contains planning targets. Planning targets are typically set at the beginning of a spray season.</div>

[DateGroup](/wiki/show/MDSS/DateGroup)

<div>This view aggregates dates from all 3 spray levels.</div>

plannedTeamRollup

### 3\. [FinishConstruct](/wiki/show/MDSS/FinishConstruct)

 [PostProcess](/wiki/show/MDSS/PostProcess)

<div>While the post processing phase is defined for all [QueryBuilders](/wiki/show/MDSS/QueryBuilders), it is only overridden by the IRS query builder. The postProcess function is segregated into 3 different sections: operatorAggregation, teamAggregation, and areaAggregation. If the query contains selectables for one of these levels then a new IRSQB is instiantiated and used to aggregate the planning targets. This new IRSQB pulls from the planning table (resource_target, aggregated into [ResourceTargetView](/wiki/show/MDSS/ResourceTargetView)). The initial IRSQB is then modified to only contain the actuals (targets and activity) and it is then joined with the initial IRSQB, effectively joining the planning with the actuals.</div>

### The Final Resultant Query

<div>

<pre>WITH RECURSIVE geo_displayLabel AS (
SELECT geo.id, geo_id, COALESCE( geoLabel.m_alaria_default_locale, geoLabel.default_locale) || ' (' || 
COALESCE( typeLabel.m_alaria_default_locale, typeLabel.default_locale) ||
COALESCE( ' : ' || termLabel.m_alaria_default_locale, ' : ' || termLabel.default_locale, '') || ')' AS label
FROM  
geo_entity geo 
INNER JOIN geo_entity_entity_label geoLabel ON geo.entity_label = geoLabel.id
INNER JOIN md_type md ON geo.type =  (md.package_name || '.' || md.type_name)
INNER JOIN metadata_display_label typeLabel ON md.display_label = typeLabel.id 
LEFT JOIN term AS term ON term.id = geo.term 
LEFT JOIN term_term_display_label AS termLabel ON termLabel.id = term.term_display_label 
),
insecticideView AS (
SELECT insecticide_brand.id,
COALESCE(start_date,'1900-01-01'::date) start_date,
insecticide_brand.disease disease,
COALESCE(end_Date,'2100-01-01'::date) end_date, 
unit_quantifier*(concentration_quantifier/100.0) AS active_ingredient_per_can,
enum_name spray_unit,
(SELECT default_locale FROM metadata_display_label md WHERE enumeration_master.display_label = md.id) targetUnit_displayLabel,
(CASE WHEN enum_name = 'ROOM' THEN room  WHEN enum_name = 'STRUCTURE' THEN structure_area WHEN enum_name = 'HOUSEHOLD' THEN household END ) AS unit_area,
unit_nozzle_area_coverage unit_nozzle_area_coverage,
((unit_quantifier*units_per_application*(concentration_quantifier/100.0)) / unit_nozzle_area_coverage )  AS standard_application_rate,
(1000.0 * (unit_quantifier*units_per_application*(concentration_quantifier/100.0)) / unit_nozzle_area_coverage ) AS standard_application_rate_mg,
unit_nozzle_area_coverage/(CASE WHEN enum_name = 'ROOM' THEN room WHEN enum_name = 'STRUCTURE' THEN structure_area WHEN enum_name = 'HOUSEHOLD' THEN household END ) AS units_per_can
FROM area_standards AS area_standards,
insecticide_brand AS insecticide_brand,
enumeration_master enumeration_master
WHERE 
enumeration_master.id = target_unit_c 
),
dateGroups AS (
-- GENERATED BY: DateGroups 
SELECT 
get_epiWeek_from_date(spray_date,0) ::varchar AS dategroup_epiweek, 
spray_date ::date AS spray_date 

FROM 
( 
  SELECT DISTINCT spray_date, disease FROM abstract_spray a INNER JOIN 
  ( 
    SELECT id, disease FROM 
    ( 
      SELECT id, disease ::varchar AS disease FROM operator_spray 
      UNION ALL 
      SELECT id, disease ::varchar AS disease FROM zone_spray 
      UNION ALL 
      SELECT id, disease ::varchar AS disease FROM team_spray 
    ) levels 
  ) diseases ON diseases.id = a.id  
) date_joined 

),
allActuals AS (
-- GENERATED BY: ActualOperatorSprayTarget 
-- LEVEL: 1 
SELECT 
operator_spray.id ::varchar AS id, 
spray_team.team_id ::text AS sprayteam_defaultLocale, 
brand ::varchar AS brand, 
spray_date ::date AS spray_date, 
operator_spray.disease ::varchar AS disease 

FROM 
operator_spray AS operator_spray 
INNER JOIN abstract_spray AS abstract_spray ON abstract_spray.id = operator_spray.id 
AND operator_spray.disease = '0kur3nsmxnij1l1v5kihis3irfbau8ooitvozp9y4b6h11bqy4ue95sdl815u410' 
LEFT JOIN spray_team AS spray_team ON spray_team.id = operator_spray.spray_team 

 UNION ALL 
-- GENERATED BY: ActualTeamSprayTarget 
-- LEVEL: 2 
SELECT 
team_spray.id ::varchar AS id, 
spray_team.team_id ::text AS sprayteam_defaultLocale, 
brand ::varchar AS brand, 
spray_date ::date AS spray_date, 
team_spray.disease ::varchar AS disease 

FROM 
team_spray AS team_spray 
INNER JOIN abstract_spray AS abstract_spray ON abstract_spray.id = team_spray.id 
AND team_spray.disease = '0kur3nsmxnij1l1v5kihis3irfbau8ooitvozp9y4b6h11bqy4ue95sdl815u410' 
INNER JOIN spray_team AS spray_team ON team_spray.spray_team = spray_team.id 

 UNION ALL 
-- GENERATED BY: ActualZoneSprayTarget 
-- LEVEL: 3 
SELECT 
zone_spray.id ::varchar AS id, 
spray_team.team_id ::text AS sprayteam_defaultLocale, 
brand ::varchar AS brand, 
spray_date ::date AS spray_date, 
zone_spray.disease ::varchar AS disease 

FROM 
zone_spray AS zone_spray 
INNER JOIN abstract_spray AS abstract_spray ON abstract_spray.id = zone_spray.id 
AND zone_spray.disease = '0kur3nsmxnij1l1v5kihis3irfbau8ooitvozp9y4b6h11bqy4ue95sdl815u410' 
LEFT JOIN team_spray_status AS team_spray_status ON 
zone_spray.id = team_spray_status.spray 
INNER JOIN spray_team AS spray_team ON team_spray_status.spray_team = spray_team.id 

),
sprayView AS (
-- GENERATED BY: ActualJoin 
SELECT 
a.id /*[regular]*/, 
a.sprayteam_defaultLocale /*[regular]*/, 
dateGroups.dategroup_epiweek ::varchar AS dategroup_epiweek /*[regular]*/, 
a.brand ::varchar AS brand /*[regular]*/, 
a.spray_date ::date AS spray_date /*[regular]*/, 
a.disease /*[regular]*/ 

FROM 
allActuals a LEFT JOIN dateGroups ON dateGroups.spray_date = a.spray_date 
 GROUP BY 
id,sprayteam_defaultLocale,dategroup_epiweek,brand,a.spray_date,disease 
)
SELECT 
     (sprayteam_defaultLocale) AS sprayteam_defaultLocale,
     (activeIngredient_displayLabel) AS activeIngredient_displayLabel,
     ((get_epiWeek_from_date(abstract_spray_2.spray_date,0))) AS DATEGROUP_EPIWEEK,
     (count(*) over()) AS dss_vector_solutions__window_count
FROM (SELECT NULL) spoofTable ,
     sprayView abstract_spray_2 LEFT JOIN insecticideView insecticideView ON abstract_spray_2.brand = insecticideView.id AND 
insecticideView.disease = abstract_spray_2.disease  
AND ((abstract_spray_2.spray_date) >= (insecticideView.start_date) 
AND (abstract_spray_2.spray_date) <= (insecticideView.end_date)) 
 ,
     (
       SELECT insecticide_brand.id AS id, term0.name AS activeIngredient_displayLabel
       FROM insecticide_brand AS insecticide_brand
       LEFT JOIN term AS term0 ON insecticide_brand.active_ingredient = term0.id
     ) insecticide_brand_3_active_ingredient,
     insecticide_brand insecticide_brand_3 
WHERE insecticide_brand_3.id = insecticide_brand_3_active_ingredient.id
AND insecticide_brand_3.id = (abstract_spray_2.brand)</pre>

</div>

<div>Its important to note that when running these queries in PGAdmin, you need to set the search path before running them:</div>

<pre>set search_path TO ddms;</pre>

<div>This is because the data lives within the _ddms_ schema.</div>