<template>
  <div class="container-fluid">
    <!-- Header -->
    <header class="bg-primary text-white py-4 mb-4">
      <div class="container">
        <div class="row align-items-center">
          <div class="col-md-8">
            <h1 class="mb-0">
              <i class="fas fa-network-wired me-3"></i>Network Calculator
            </h1>
            <p class="mb-0 mt-2">
              Calculate Network ID, Broadcast, and IP addresses using FLSM and
              VLSM
            </p>
          </div>
          <div class="col-md-4 text-start">
            <i class="fas fa-server fa-3x opacity-75"></i>
          </div>
        </div>
      </div>
    </header>

    <div class="container">
      <!-- Input Form -->
      <div class="row mb-4">
        <div class="col-12">
          <div class="card shadow-sm">
            <div class="card-header bg-light">
              <h3 class="card-title mb-0">
                <i class="fas fa-edit me-2"></i>Enter Network Data
              </h3>
            </div>
            <div class="card-body">
              <form @submit.prevent="calculateNetworks">
                <div class="row">
                  <div class="col-md-6 mb-3">
                    <label for="ipAddress" class="form-label"
                      >Base IP Address:</label
                    >
                    <input
                      type="text"
                      class="form-control"
                      id="ipAddress"
                      v-model="ipAddress"
                      placeholder="Example: 192.168.1.0/24"
                      required
                    />
                    <div class="form-text">
                      Enter IP address with subnet mask (e.g., 192.168.1.0/24)
                    </div>
                  </div>
                  <div class="col-md-6 mb-3">
                    <label for="subnetCount" class="form-label"
                      >Number of Subnets:</label
                    >
                    <input
                      type="number"
                      class="form-control"
                      id="subnetCount"
                      v-model.number="subnetCount"
                      min="1"
                      max="20"
                      required
                    />
                    <div class="form-text">Required Number of Subnets</div>
                  </div>
                </div>

                <div class="mb-3">
                  <label class="form-label">Number of Hosts per Subnet:</label>
                  <div class="row">
                    <div
                      v-for="i in subnetCount"
                      :key="i"
                      class="col-md-6 col-lg-4 hosts-input-group"
                    >
                      <label :for="`hosts${i}`" class="form-label"
                        >Network {{ i }}:</label
                      >
                      <input
                        type="number"
                        class="form-control"
                        :id="`hosts${i}`"
                        v-model.number="hostsArray[i - 1]"
                        min="1"
                        max="65534"
                        required
                      />
                    </div>
                  </div>
                </div>

                <div class="d-grid d-md-flex justify-content-md-center gap-2">
                  <button type="submit" class="btn btn-success me-md-2">
                    <i class="fas fa-calculator me-2"></i>Network Calculator
                  </button>
                  <button
                    type="button"
                    class="btn btn-outline-secondary"
                    @click="clearResults"
                  >
                    <i class="fas fa-trash me-2"></i>Clear
                  </button>
                </div>
              </form>
            </div>
          </div>
        </div>
      </div>

      <!-- Results -->
      <div v-if="showResults" class="row">
        <div class="col-lg-6 mb-4">
          <div class="card shadow-sm h-100">
            <div class="card-header bg-info text-white">
              <h4 class="card-title mb-0">
                <i class="fas fa-equals me-2"></i>FLSM (Fixed Length Subnet
                Masking)
              </h4>
            </div>
            <div class="card-body">
              <div
                v-for="result in flsmResults"
                :key="`flsm-${result.subnet}`"
                class="network-item position-relative"
              >
                <span class="badge bg-primary efficiency-badge"
                  >{{ result.efficiency }}% Efficiency</span
                >
                <div class="network-header">
                  <i class="fas fa-network-wired me-2"></i>Network
                  {{ result.subnet }}
                </div>
                <div class="info-row">
                  <span class="info-label">Network ID:</span>
                  <span class="info-value"
                    >{{ result.network }}/{{ result.cidr }}</span
                  >
                </div>
                <div class="info-row">
                  <span class="info-label">Subnet Mask:</span>
                  <span class="info-value">{{ result.subnetMask }}</span>
                </div>
                <div class="info-row">
                  <span class="info-label">Broadcast:</span>
                  <span class="info-value">{{ result.broadcast }}</span>
                </div>
                <div class="info-row">
                  <span class="info-label">Usable Range:</span>
                  <span class="info-value"
                    >{{ result.firstUsable }} - {{ result.lastUsable }}</span
                  >
                </div>
                <div class="info-row">
                  <span class="info-label">Total Hosts:</span>
                  <span class="info-value">{{ result.totalHosts }}</span>
                </div>
                <div class="info-row">
                  <span class="info-label">Required Hosts:</span>
                  <span class="info-value">{{ result.usedHosts }}</span>
                </div>
                <div class="info-row">
                  <span class="info-label">Unused Hosts:</span>
                  <span class="info-value text-warning">{{
                    result.unusedHosts
                  }}</span>
                </div>
                <div v-if="result.unusedRanges.length > 0" class="unused-ips">
                  <h6>
                    <i class="fas fa-exclamation-triangle me-2"></i>Unused
                    Addresses:
                  </h6>
                  <span
                    v-for="range in result.unusedRanges"
                    :key="range"
                    class="ip-range"
                    >{{ range }}</span
                  >
                </div>
              </div>
            </div>
          </div>
        </div>

        <div class="col-lg-6 mb-4">
          <div class="card shadow-sm h-100">
            <div class="card-header bg-warning text-dark">
              <h4 class="card-title mb-0">
                <i class="fas fa-layer-group me-2"></i>VLSM (Variable Length
                Subnet Masking)
              </h4>
            </div>
            <div class="card-body">
              <div
                v-for="result in vlsmResults"
                :key="`vlsm-${result.subnet}`"
                class="network-item position-relative"
              >
                <span class="badge bg-success efficiency-badge"
                  >{{ result.efficiency }}% Efficiency</span
                >
                <div class="network-header">
                  <i class="fas fa-layer-group me-2"></i>Network
                  {{ result.subnet }}
                </div>
                <div class="info-row">
                  <span class="info-label">Network ID:</span>
                  <span class="info-value"
                    >{{ result.network }}/{{ result.cidr }}</span
                  >
                </div>
                <div class="info-row">
                  <span class="info-label">Subnet Mask:</span>
                  <span class="info-value">{{ result.subnetMask }}</span>
                </div>
                <div class="info-row">
                  <span class="info-label">Broadcast:</span>
                  <span class="info-value">{{ result.broadcast }}</span>
                </div>
                <div class="info-row">
                  <span class="info-label">Usable Range:</span>
                  <span class="info-value"
                    >{{ result.firstUsable }} - {{ result.lastUsable }}</span
                  >
                </div>
                <div class="info-row">
                  <span class="info-label">Total Hosts:</span>
                  <span class="info-value">{{ result.totalHosts }}</span>
                </div>
                <div class="info-row">
                  <span class="info-label">Required Hosts:</span>
                  <span class="info-value">{{ result.usedHosts }}</span>
                </div>
                <div class="info-row">
                  <span class="info-label">Unused Hosts:</span>
                  <span class="info-value text-warning">{{
                    result.unusedHosts
                  }}</span>
                </div>
                <div v-if="result.unusedRanges.length > 0" class="unused-ips">
                  <h6>
                    <i class="fas fa-exclamation-triangle me-2"></i>Unused
                    Addresses:
                  </h6>
                  <span
                    v-for="range in result.unusedRanges"
                    :key="range"
                    class="ip-range"
                    >{{ range }}</span
                  >
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Summary -->
      <div v-if="showResults" class="row mt-4">
        <div class="col-12">
          <div class="card shadow-sm">
            <div class="card-header bg-success text-white">
              <h4 class="card-title mb-0">
                <i class="fas fa-chart-pie me-2"></i>Address Usage Summary
              </h4>
            </div>
            <div class="card-body">
              <div class="row">
                <div class="col-md-6">
                  <div class="alert alert-info alert-custom">
                    <h5><i class="fas fa-equals me-2"></i>FLSM – Summary</h5>
                    <div class="row">
                      <div class="col-6">Total Addresses:</div>
                      <div class="col-6">
                        <strong>{{ flsmTotalHosts.toLocaleString() }}</strong>
                      </div>
                    </div>
                    <div class="row">
                      <div class="col-6">Unused Addresses:</div>
                      <div class="col-6">
                        <strong class="text-warning">{{
                          flsmTotalUnused.toLocaleString()
                        }}</strong>
                      </div>
                    </div>
                    <div class="row">
                      <div class="col-6">Overall Efficiency:</div>
                      <div class="col-6">
                        <strong class="text-primary"
                          >{{ flsmEfficiency }}%</strong
                        >
                      </div>
                    </div>
                    <div class="progress progress-custom mt-2">
                      <div
                        class="progress-bar bg-info"
                        :style="`width: ${flsmEfficiency}%`"
                      ></div>
                    </div>
                  </div>
                </div>
                <div class="col-md-6">
                  <div class="alert alert-warning alert-custom">
                    <h5>
                      <i class="fas fa-layer-group me-2"></i>VLSM – Summary
                    </h5>
                    <div class="row">
                      <div class="col-6">Total Addresses:</div>
                      <div class="col-6">
                        <strong>{{ vlsmTotalHosts.toLocaleString() }}</strong>
                      </div>
                    </div>
                    <div class="row">
                      <div class="col-6">Unused Addresses:</div>
                      <div class="col-6">
                        <strong class="text-warning">{{
                          vlsmTotalUnused.toLocaleString()
                        }}</strong>
                      </div>
                    </div>
                    <div class="row">
                      <div class="col-6">Overall Efficiency:</div>
                      <div class="col-6">
                        <strong class="text-success"
                          >{{ vlsmEfficiency }}%</strong
                        >
                      </div>
                    </div>
                    <div class="progress progress-custom mt-2">
                      <div
                        class="progress-bar bg-warning"
                        :style="`width: ${vlsmEfficiency}%`"
                      ></div>
                    </div>
                  </div>
                </div>
              </div>
              <div class="row mt-3">
                <div class="col-12">
                  <div class="alert alert-success alert-custom">
                    <h5><i class="fas fa-chart-line me-2"></i>Comparison</h5>
                    <p class="mb-2">
                      <strong>VLSM is more efficient by:</strong>
                      <span class="badge bg-success fs-6"
                        >{{ efficiencyDifference }}%</span
                      >
                    </p>
                    <p class="mb-0">
                      <strong>IP Address Savings:</strong>
                      <span class="badge bg-primary fs-6">{{
                        addressSavings.toLocaleString()
                      }}</span>
                      IP Addresses
                    </p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Footer -->
    <footer class="bg-dark text-white text-center py-3 mt-5">
      <div class="container">
        <p class="mb-0">
          &copy; 2024 Network Calculator – A Tool for Calculating FLSM and VLSM
        </p>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref, computed, watch } from "vue";

// Reactive data
const ipAddress = ref("192.168.1.0/24");
const subnetCount = ref(4);
const hostsArray = ref([30, 20, 10, 5]);
const flsmResults = ref([]);
const vlsmResults = ref([]);
const showResults = ref(false);

// Watch subnet count to update hosts array
watch(subnetCount, (newCount) => {
  const currentLength = hostsArray.value.length;
  if (newCount > currentLength) {
    // Add new entries with random values
    for (let i = currentLength; i < newCount; i++) {
      hostsArray.value.push(Math.pow(2, Math.floor(Math.random() * 6) + 2));
    }
  } else if (newCount < currentLength) {
    // Remove excess entries
    hostsArray.value = hostsArray.value.slice(0, newCount);
  }
});

// Computed properties for summary
const flsmTotalUnused = computed(() =>
  flsmResults.value.reduce((sum, result) => sum + result.unusedHosts, 0)
);

const vlsmTotalUnused = computed(() =>
  vlsmResults.value.reduce((sum, result) => sum + result.unusedHosts, 0)
);

const flsmTotalHosts = computed(() =>
  flsmResults.value.reduce((sum, result) => sum + result.totalHosts, 0)
);

const vlsmTotalHosts = computed(() =>
  vlsmResults.value.reduce((sum, result) => sum + result.totalHosts, 0)
);

const flsmEfficiency = computed(() =>
  flsmTotalHosts.value > 0
    ? (
        ((flsmTotalHosts.value - flsmTotalUnused.value) /
          flsmTotalHosts.value) *
        100
      ).toFixed(1)
    : "0.0"
);

const vlsmEfficiency = computed(() =>
  vlsmTotalHosts.value > 0
    ? (
        ((vlsmTotalHosts.value - vlsmTotalUnused.value) /
          vlsmTotalHosts.value) *
        100
      ).toFixed(1)
    : "0.0"
);

const efficiencyDifference = computed(() =>
  (parseFloat(vlsmEfficiency.value) - parseFloat(flsmEfficiency.value)).toFixed(
    1
  )
);

const addressSavings = computed(
  () => flsmTotalUnused.value - vlsmTotalUnused.value
);

// Utility functions
function ipToNumber(ip) {
  return (
    ip.split(".").reduce((acc, octet) => (acc << 8) + parseInt(octet), 0) >>> 0
  );
}

function numberToIp(num) {
  return [
    (num >>> 24) & 255,
    (num >>> 16) & 255,
    (num >>> 8) & 255,
    num & 255,
  ].join(".");
}

function cidrToSubnetMask(cidr) {
  const mask = (0xffffffff << (32 - cidr)) >>> 0;
  return numberToIp(mask);
}

function calculateRequiredBits(hosts) {
  return Math.ceil(Math.log2(hosts + 2)); // +2 for network and broadcast
}

function calculateFLSM(baseIp, baseCidr, subnets, hostsArray) {
  // const maxHosts = Math.max(...hostsArray);
  // const requiredBits = calculateRequiredBits(maxHosts);
  const subnetBits = Math.ceil(Math.log2(subnets.length));
  const newCidr = baseCidr + subnetBits;

  if (newCidr > 30) {
    throw new Error("Number of subnets is too large for the given address");
  }

  const subnetSize = Math.pow(2, 32 - newCidr);
  const baseNum = ipToNumber(baseIp);
  const results = [];

  for (let i = 0; i < subnets.length; i++) {
    const networkNum = baseNum + i * subnetSize;
    const broadcastNum = networkNum + subnetSize - 1;
    const firstUsableNum = networkNum + 1;
    const lastUsableNum = broadcastNum - 1;

    const network = numberToIp(networkNum);
    const broadcast = numberToIp(broadcastNum);
    const firstUsable = numberToIp(firstUsableNum);
    const lastUsable = numberToIp(lastUsableNum);

    const totalHosts = subnetSize - 2;
    const usedHosts = hostsArray[i];
    const unusedHosts = totalHosts - usedHosts;

    const unusedRanges = [];
    if (unusedHosts > 0) {
      const startUnused = firstUsableNum + usedHosts;
      const endUnused = lastUsableNum;
      if (startUnused <= endUnused) {
        unusedRanges.push(
          `${numberToIp(startUnused)} - ${numberToIp(endUnused)}`
        );
      }
    }

    results.push({
      subnet: i + 1,
      network,
      cidr: newCidr,
      subnetMask: cidrToSubnetMask(newCidr),
      broadcast,
      firstUsable,
      lastUsable,
      totalHosts,
      usedHosts,
      unusedHosts,
      unusedRanges,
      efficiency: ((usedHosts / totalHosts) * 100).toFixed(1),
    });
  }

  return results;
}

function calculateVLSM(baseIp, baseCidr, hostsArray) {
  const sortedHosts = hostsArray
    .map((hosts, index) => ({ hosts, originalIndex: index }))
    .sort((a, b) => b.hosts - a.hosts);

  const baseNum = ipToNumber(baseIp);
  let currentNum = baseNum;
  const results = [];

  for (const { hosts, originalIndex } of sortedHosts) {
    const requiredBits = calculateRequiredBits(hosts);
    const newCidr = 32 - requiredBits;
    const subnetSize = Math.pow(2, requiredBits);

    const alignedNum = Math.floor(currentNum / subnetSize) * subnetSize;
    if (alignedNum < currentNum) {
      currentNum = alignedNum + subnetSize;
    } else {
      currentNum = alignedNum;
    }

    const networkNum = currentNum;
    const broadcastNum = networkNum + subnetSize - 1;
    const firstUsableNum = networkNum + 1;
    const lastUsableNum = broadcastNum - 1;

    const network = numberToIp(networkNum);
    const broadcast = numberToIp(broadcastNum);
    const firstUsable = numberToIp(firstUsableNum);
    const lastUsable = numberToIp(lastUsableNum);

    const totalHosts = subnetSize - 2;
    const unusedHosts = totalHosts - hosts;

    const unusedRanges = [];
    if (unusedHosts > 0) {
      const startUnused = firstUsableNum + hosts;
      const endUnused = lastUsableNum;
      if (startUnused <= endUnused) {
        unusedRanges.push(
          `${numberToIp(startUnused)} - ${numberToIp(endUnused)}`
        );
      }
    }

    results.push({
      subnet: originalIndex + 1,
      network,
      cidr: newCidr,
      subnetMask: cidrToSubnetMask(newCidr),
      broadcast,
      firstUsable,
      lastUsable,
      totalHosts,
      usedHosts: hosts,
      unusedHosts,
      unusedRanges,
      efficiency: ((hosts / totalHosts) * 100).toFixed(1),
    });

    currentNum += subnetSize;
  }

  return results.sort((a, b) => a.subnet - b.subnet);
}

function calculateNetworks() {
  try {
    const ipInput = ipAddress.value.trim();

    if (!ipInput.includes("/")) {
      throw new Error(
        "Please enter IP address with subnet mask (e.g., 192.168.1.0/24)"
      );
    }

    const [baseIp, cidr] = ipInput.split("/");
    const baseCidr = parseInt(cidr);

    if (baseCidr < 8 || baseCidr > 30) {
      throw new Error("CIDR value must be between 8 and 30");
    }

    // Validate hosts array
    for (let i = 0; i < hostsArray.value.length; i++) {
      if (hostsArray.value[i] < 1) {
        throw new Error(
          `Number of hosts in network ${i + 1} must be greater than 0`
        );
      }
    }

    // Calculate FLSM and VLSM
    flsmResults.value = calculateFLSM(
      baseIp,
      baseCidr,
      Array(subnetCount.value).fill(0),
      hostsArray.value
    );
    vlsmResults.value = calculateVLSM(baseIp, baseCidr, hostsArray.value);

    showResults.value = true;

    // Scroll to results
    setTimeout(() => {
      const resultsElement = document.querySelector("#results");
      if (resultsElement) {
        resultsElement.scrollIntoView({ behavior: "smooth" });
      }
    }, 100);
  } catch (error) {
    alert("Error: " + error.message);
  }
}

function clearResults() {
  showResults.value = false;
  ipAddress.value = "192.168.1.0/24";
  subnetCount.value = 4;
  hostsArray.value = [30, 20, 10, 5];
  flsmResults.value = [];
  vlsmResults.value = [];
}
</script>

<style scoped>
body {
  font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
  background-color: #f8f9fa;
  line-height: 1.6;
}

.card {
  border: none;
  border-radius: 10px;
  transition: transform 0.2s ease-in-out;
}

.card:hover {
  transform: translateY(-2px);
}

.card-header {
  border-radius: 10px 10px 0 0 !important;
  font-weight: 600;
}

.form-control:focus {
  border-color: #0d6efd;
  box-shadow: 0 0 0 0.2rem rgba(13, 110, 253, 0.25);
}

.btn {
  border-radius: 8px;
  font-weight: 500;
  transition: all 0.2s ease-in-out;
}

.btn:hover {
  transform: translateY(-1px);
}

.network-item {
  background: linear-gradient(135deg, #f8f9fa 0%, #e9ecef 100%);
  border: 1px solid #dee2e6;
  border-radius: 8px;
  padding: 15px;
  margin-bottom: 15px;
  transition: all 0.2s ease-in-out;
}

.network-item:hover {
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  transform: translateY(-1px);
}

.network-header {
  background: linear-gradient(135deg, #007bff 0%, #0056b3 100%);
  color: white;
  padding: 10px 15px;
  border-radius: 6px;
  margin-bottom: 10px;
  font-weight: 600;
}

.info-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 8px 0;
  border-bottom: 1px solid #e9ecef;
}

.info-row:last-child {
  border-bottom: none;
}

.info-label {
  font-weight: 600;
  color: #495057;
}

.info-value {
  font-family: "Courier New", monospace;
  background-color: #f8f9fa;
  padding: 4px 8px;
  border-radius: 4px;
  color: #212529;
}

.unused-ips {
  background-color: #fff3cd;
  border: 1px solid #ffeaa7;
  border-radius: 6px;
  padding: 10px;
  margin-top: 10px;
}

.unused-ips h6 {
  color: #856404;
  margin-bottom: 8px;
}

.ip-range {
  font-family: "Courier New", monospace;
  background-color: #ffffff;
  padding: 4px 8px;
  border-radius: 4px;
  margin: 2px;
  display: inline-block;
  border: 1px solid #ffeaa7;
}

.efficiency-badge {
  position: absolute;
  top: 10px;
  left: 10px;
  z-index: 10;
}

.hosts-input-group {
  margin-bottom: 10px;
}

.hosts-input-group label {
  font-weight: 500;
  color: #495057;
}

.alert-custom {
  border-radius: 8px;
  border: none;
  font-weight: 500;
}

.progress-custom {
  height: 8px;
  border-radius: 4px;
}

@media (max-width: 768px) {
  .info-row {
    flex-direction: column;
    align-items: flex-start;
    gap: 5px;
  }

  .info-value {
    width: 100%;
    text-align: center;
  }
}
</style>
