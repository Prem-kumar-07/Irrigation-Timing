import java.util.HashMap;
import java.util.Map;
class Crop {
    private String name;
    private double smdThreshold;
    private double etThreshold;
    private double maxIrrigationDepth;

    public Crop(String name, double smdThreshold, double etThreshold, double maxIrrigationDepth) {
        this.name = name;
        this.smdThreshold = smdThreshold;
        this.etThreshold = etThreshold;
        this.maxIrrigationDepth = maxIrrigationDepth;
    }
    public String getName() { return name; }
    public double getSmdThreshold() { return smdThreshold; }
    public double getEtThreshold() { return etThreshold; }
    public double getMaxIrrigationDepth() { return maxIrrigationDepth; }
}
class SensorData {
    private double currentSMD;
    private double cumulativeETc;

    public SensorData(double currentSMD, double cumulativeETc) {
        this.currentSMD = currentSMD;
        this.cumulativeETc = cumulativeETc;
    }
    public double getCurrentSMD() { return currentSMD; }
    public double getCumulativeETc() { return cumulativeETc; }
}
class IrrigationChecker {

    /**
     * @param crop The crop parameters.
     * @param data The current sensor readings for that crop.
     * @return A map containing the decision details.
     */
    public static Map<String, Object> checkNeed(Crop crop, SensorData data) {
        Map<String, Object> result = new HashMap<>();
        
        double smd = data.getCurrentSMD();
        double et = data.getCumulativeETc();
        
        result.put("Crop", crop.getName());
        result.put("Irrigation Needed", "NO");
        result.put("Reason", "Conditions met. No irrigation needed.");
        result.put("Amount (mm)", 0.0);
        if (smd > crop.getSmdThreshold()) {
            double amount = Math.min(smd, crop.getMaxIrrigationDepth());
            result.put("Irrigation Needed", "YES");
            result.put("Reason", String.format("SMD (%.1f mm) exceeds threshold (%.1f mm).", smd, crop.getSmdThreshold()));
            result.put("Amount (mm)", amount);
            return result;
        }
        if (et >= crop.getEtThreshold()) {
            double amount = Math.min(et, crop.getMaxIrrigationDepth());
            result.put("Irrigation Needed", "YES");
            result.put("Reason", String.format("Cumulative ET (%.1f mm) exceeds threshold (%.1f mm).", et, crop.getEtThreshold()));
            result.put("Amount (mm)", amount);
            return result;
        }

        return result;
    }
}
public class IrrigationTiming {
    public static void main(String[] args) {
        Map<String, Crop> cropLibrary = new HashMap<>();
        cropLibrary.put("Corn", new Crop("Corn", 40.0, 25.0, 50.0));
        cropLibrary.put("Wheat", new Crop("Wheat", 60.0, 35.0, 4));
    }
}
