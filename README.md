# Municipal GIS System

A spatial document management system for municipalities, combining property data with zoning information and municipal documents.

**Stack**: Clojure + PostGIS + Alfresco + React-Leaflet + UIx

## Features

- **Spatial Queries**: Find properties by zoning, tax value, distance from landmarks
- **Document Integration**: Link ordinances, permits, and assessments to properties  
- **Interactive Mapping**: Click parcels to see details and related documents
- **AI Integration**: Natural language queries via Claude MCP server

## Project Configuration

### deps.edn
```clojure
{:paths ["src" "resources"]
 :deps {org.clojure/clojure {:mvn/version "1.12.1"}
        org.clojure/clojurescript {:mvn/version "1.11.132"}
        
        ;; Backend - Ring stack
        ring/ring-core {:mvn/version "1.12.2"}
        ring/ring-jetty-adapter {:mvn/version "1.12.2"} 
        ring/ring-json {:mvn/version "0.5.1"}
        ring/ring-cors {:mvn/version "0.1.13"}
        compojure/compojure {:mvn/version "1.7.1"}
        
        ;; Database - PostGIS
        com.github.seancorfield/next.jdbc {:mvn/version "1.3.939"}
        com.github.seancorfield/honeysql {:mvn/version "2.6.1196"}
        org.postgresql/postgresql {:mvn/version "42.7.4"}
        
        ;; Frontend - React/UIx
        com.pitch/uix.core {:mvn/version "1.2.0"}
        com.pitch/uix.dom {:mvn/version "1.2.0"}}
        
 :aliases
 {:run-m {:main-opts ["-m" "tbrooke.geo"]}
  :run-x {:ns-default tbrooke.geo
          :exec-fn greet
          :exec-args {:name "Clojure"}}
  :build {:deps {io.github.clojure/tools.build
                 {:mvn/version "0.10.10"}}
          :ns-default build}
  :test {:extra-paths ["test"]
         :extra-deps {org.clojure/test.check {:mvn/version "1.1.1"}
                      io.github.cognitect-labs/test-runner {:git/tag "v0.5.1" :git/sha "dfb30dd"}}}
  
  ;; Development aliases
  :dev {:extra-deps {thheller/shadow-cljs {:mvn/version "2.28.10"}}}
  :shadow {:extra-deps {thheller/shadow-cljs {:mvn/version "2.28.10"}}
           :main-opts ["-m" "shadow.cljs.devtools.cli"]}
  :server {:main-opts ["-m" "tbrooke.geo.server"]}
  
  ;; nREPL for AI/MCP server connection (port 7888)
  :nrepl {:extra-paths ["test"] 
          :extra-deps {nrepl/nrepl {:mvn/version "1.3.1"}}
          ;; this allows nrepl to interrupt runaway repl evals
          :jvm-opts ["-Djdk.attach.allowAttachSelf"]
          :main-opts ["-m" "nrepl.cmdline" "--port" "7888"]}
  
  ;; CIDER REPL for regular development (random port)
  :repl {:extra-deps {nrepl/nrepl {:mvn/version "1.3.1"}
                      cider/cider-nrepl {:mvn/version "0.50.2"}}
         :main-opts ["-m" "nrepl.cmdline" "--middleware" "[cider.nrepl/cider-middleware]"]}}}
```

### shadow-cljs.edn
```clojure
{:deps {:aliases [:dev]}
 :builds {:app {:target :browser
                :output-dir "resources/public/js"
                :asset-path "/js"
                :modules {:main {:init-fn tbrooke.geo.app/init}}}}}
```

## Project Structure

```
tbrooke.geo/
├── deps.edn                    # Project dependencies
├── shadow-cljs.edn            # ClojureScript build config
├── build.clj                   # Sean's build script  
├── src/
│   ├── tbrooke/
│   │   └── geo/
│   │       ├── core.clj        # Main entry point
│   │       ├── server.clj      # Ring server
│   │       ├── spatial.clj     # PostGIS/HoneySQL queries
│   │       └── alfresco.clj    # Alfresco integration
│   └── tbrooke/
│       └── geo/
│           └── app.cljs        # UIx frontend
├── resources/
│   └── public/
│       ├── index.html          # Frontend HTML
│       └── js/                 # Compiled ClojureScript
├── test/
│   └── tbrooke/
│       └── geo/
│           └── core_test.clj
└── target/                     # Build outputs
```

## Development Setup

### Prerequisites
- PostgreSQL with PostGIS extension
- Alfresco Community Edition (optional)
- Java 17+

### Database Setup
```sql
CREATE DATABASE municipal_gis;
CREATE EXTENSION postgis;

-- Import your parcel and zoning data
-- Example: shp2pgsql -s 4326 parcels.shp parcels | psql municipal_gis
```

### Development Workflow

```bash
# 1. Start the nREPL for Claude MCP integration
clj -M:nrepl
# → Starts on port 7888 for Claude Desktop

# 2. Start the backend server  
clj -M:server
# → Ring server on http://localhost:3000

# 3. Start frontend development
clj -M:shadow watch app
# → ClojureScript builds to resources/public/js

# 4. Optional: CIDER REPL for editor integration
clj -M:repl
```

## Code Examples

### Frontend (UIx + React-Leaflet)

```clojure
;; src/tbrooke/geo/app.cljs
(ns tbrooke.geo.app
  (:require [uix.core :as uix :refer [defui $]]
            [uix.dom]
            ["react-leaflet" :as rl]))

(defui map-component [{:keys [parcels on-parcel-click]}]
  ($ rl/MapContainer 
     {:center #js [35.65 -80.6] 
      :zoom 14 
      :style #js {:height "500px"}}
     
     ;; Base tile layer
     ($ rl/TileLayer 
        {:url "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png"})
     
     ;; GeoServer WMS layer for parcels
     ($ rl/WMSTileLayer
        {:url "/geoserver/wms"
         :layers "china-grove:parcels"
         :format "image/png"
         :transparent true})
     
     ;; Render query results as overlays
     (map (fn [parcel]
            ($ rl/GeoJSON
               {:key (:tax-id parcel)
                :data (js/JSON.parse (:geometry parcel))
                :style #js {:color "red" :weight 3}
                :eventHandlers #js {:click #(on-parcel-click parcel)}}))
          parcels)))

(defui query-panel [{:keys [on-search]}]
  (let [[zone-type set-zone-type!] (uix/use-state "")
        [min-tax set-min-tax!] (uix/use-state "")]
    
    ($ :div.query-panel
       ($ :h3 "Search Properties")
       
       ($ :select {:value zone-type 
                   :on-change #(set-zone-type! (.. % -target -value))}
          ($ :option {:value ""} "All Zones")
          ($ :option {:value "R1"} "Residential R1")
          ($ :option {:value "Commercial"} "Commercial"))
       
       ($ :input {:type "number"
                  :placeholder "Min Tax Value" 
                  :value min-tax
                  :on-change #(set-min-tax! (.. % -target -value))})
       
       ($ :button {:on-click #(on-search {:zone-type zone-type
                                          :min-tax-value (js/parseInt min-tax)})}
          "Search"))))

(defui main-app []
  (let [[parcels set-parcels!] (uix/use-state [])]
    ($ :div.app-container
       ($ map-component {:parcels parcels})
       ($ query-panel {:on-search (fn [query]
                                    (search-parcels query set-parcels!))}))))

;; API calls
(defn search-parcels [query callback]
  (-> (js/fetch "/api/parcels/search" 
                #js {:method "POST"
                     :headers #js {"Content-Type" "application/json"}
                     :body (js/JSON.stringify (clj->js query))})
      (.then #(.json %))
      (.then #(callback (js->clj % :keywordize-keys true)))))

(defn init []
  (uix.dom/render ($ main-app) (js/document.getElementById "app")))
```

### Backend (Ring + PostGIS)

```clojure
;; src/tbrooke/geo/server.clj
(ns tbrooke.geo.server
  (:require [ring.adapter.jetty :as jetty]
            [ring.middleware.json :as json]
            [ring.middleware.cors :as cors]
            [ring.util.response :as response]
            [compojure.core :refer [defroutes GET POST]]
            [compojure.route :as route]
            [honey.sql :as sql]
            [next.jdbc :as jdbc]))

(def db {:dbtype "postgresql"
         :dbname "municipal_gis" 
         :host "localhost"
         :user "postgres"
         :password "password"})

;; Spatial query builders
(defn build-parcel-search [params]
  (let [base-query {:select [:p.tax-id :p.owner :p.tax-value :z.zone-type
                            [[:raw "ST_AsGeoJSON(p.geom)"] :geometry]]
                    :from [[:parcels :p]]
                    :left-join [[:zoning :z] [:raw "ST_Contains(z.geom, p.geom)"]]}]
    (cond-> base-query
      (:zone-type params)
      (update :where conj [:= :z.zone-type (:zone-type params)])
      
      (:min-tax-value params)
      (update :where conj [:>= :p.tax-value (:min-tax-value params)])
      
      (:max-tax-value params)
      (update :where conj [:<= :p.tax-value (:max-tax-value params)]))))

(defn search-alfresco-documents [tax-id]
  ;; Integration with your Alfresco MCP server
  [{:id "doc1" :title "Property Assessment 2024" :url "/alfresco/doc1"}
   {:id "doc2" :title "Zoning Application" :url "/alfresco/doc2"}])

;; API routes
(defroutes app-routes
  (GET "/" [] (response/resource-response "index.html" {:root "public"}))
  
  (POST "/api/parcels/search" {params :body}
    (let [query (build-parcel-search params)
          results (jdbc/execute! db (sql/format query))]
      (response/response {:parcels results})))
  
  (GET "/api/parcels/:tax-id/documents" [tax-id]
    (let [docs (search-alfresco-documents tax-id)]
      (response/response {:documents docs})))
  
  (route/resources "/")
  (route/not-found "Not found"))

(def app
  (-> app-routes
      (json/wrap-json-body {:keywords? true})
      (json/wrap-json-response)
      (cors/wrap-cors :access-control-allow-origin [#".*"]
                      :access-control-allow-methods [:get :post])))

(defn start-server! []
  (jetty/run-jetty app {:port 3000 :join? false})
  (println "Server running on http://localhost:3000"))

(defn -main []
  (start-server!))
```

### Spatial Queries (HoneySQL + PostGIS)

```clojure
;; src/tbrooke/geo/spatial.clj  
(ns tbrooke.geo.spatial
  (:require [honey.sql :as sql]
            [next.jdbc :as jdbc]))

;; Helper functions for spatial operations
(defn st-contains [geom1 geom2]
  [:raw (format "ST_Contains(%s, %s)" geom1 geom2)])

(defn st-intersects [geom1 geom2]  
  [:raw (format "ST_Intersects(%s, %s)" geom1 geom2)])

(defn st-dwithin [geom1 geom2 distance]
  [:raw (format "ST_DWithin(%s, %s, %s)" geom1 geom2 distance)])

(defn st-as-geojson [geom-col]
  [[:raw (format "ST_AsGeoJSON(%s)" geom-col)] :geometry])

;; Common municipal queries
(defn parcels-by-zone [zone-type]
  {:select [:tax-id :owner :tax-value (st-as-geojson "p.geom")]
   :from [[:parcels :p] [:zoning :z]]
   :where [:and 
           (st-contains "z.geom" "p.geom")
           [:= :z.zone-type zone-type]]})

(defn zoning-summary []
  {:select [:z.zone-type
            [[:count :*] :parcel-count]
            [[:sum :p.tax-value] :total-tax-value]
            [[:avg :p.tax-value] :avg-tax-value]]
   :from [[:parcels :p]]
   :join [[:zoning :z] (st-intersects "p.geom" "z.geom")]
   :group-by [:z.zone-type]
   :order-by [[[:sum :p.tax-value] :desc]]})

(defn parcels-near-location [lon lat distance-meters]
  {:select [:tax-id :owner :tax-value 
            [[:raw "ST_Distance(geom, ST_MakePoint(?, ?))"] :distance]]
   :from [:parcels]
   :where (st-dwithin "geom" (format "ST_MakePoint(%s, %s)" lon lat) distance-meters)
   :order-by [:distance]})

;; Execute queries
(defn execute-spatial-query [db query-map]
  (jdbc/execute! db (sql/format query-map)))
```

## Usage Examples

### API Queries
```bash
# Find R1 properties over $150k
curl -X POST http://localhost:3000/api/parcels/search \
  -H "Content-Type: application/json" \
  -d '{"zone-type": "R1", "min-tax-value": 150000}'

# Get documents for a property
curl http://localhost:3000/api/parcels/12345/documents
```

### PostGIS Examples
```sql
-- Find all parcels in R1 zoning
SELECT p.tax_id, p.owner, p.tax_value
FROM parcels p, zoning z
WHERE ST_Contains(z.geom, p.geom) 
AND z.zone_type = 'R1';

-- Total tax value by zoning district
SELECT z.zone_type, 
       COUNT(*) as parcel_count,
       SUM(p.tax_value) as total_value
FROM parcels p
JOIN zoning z ON ST_Intersects(p.geom, z.geom)
GROUP BY z.zone_type
ORDER BY total_value DESC;

-- Properties within 1000 feet of schools
SELECT p.tax_id, p.owner
FROM parcels p, schools s
WHERE ST_DWithin(p.geom, s.geom, 1000);
```

### Claude MCP Integration

With the nREPL running on port 7888, you can use Claude Desktop to:
- Query your spatial database interactively
- Generate and test PostGIS queries
- Build new API endpoints
- Analyze property data

Example Claude queries:
- *"Show me all commercial properties near schools"*
- *"Generate a query to find high-value residential properties"*
- *"Help me optimize this spatial join"*
- *"Create an API endpoint for zoning variance searches"*

## Production Build

```bash
# Build frontend
clj -M:shadow release app

# Build uberjar (optional)
clj -T:build ci

# Run uberjar
java -jar target/net.clojars.tbrooke/geo-0.1.0-SNAPSHOT.jar
```

## Testing

```bash
# Run tests
clj -M:test

# Test with build
clj -T:build test
```

## Configuration

Set environment variables or update configuration:
- `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` 
- `ALFRESCO_URL`, `ALFRESCO_USER`, `ALFRESCO_PASSWORD`
- `GEOSERVER_URL` for WMS layers

## License

Copyright © 2025 Tombrooke  
Distributed under the Eclipse Public License version 1.0.